'use strict';
/*
  Informe mensual de Finanzas Mi Casita Tortuga.

  Qué hace, en orden:
    1. Decide el mes a informar (por defecto, el mes que acaba de terminar en hora de Venezuela).
    2. Lee las reservas y los gastos de ese mes en Firestore (o de un respaldo .json, para pruebas).
    3. Abre la propia app (index.html) en un Chrome sin pantalla, con esos datos, y pulsa "Descargar PDF":
       el PDF sale con el mismo código y el mismo diseño que cuando lo descargas a mano.
    4. Lo envía a Google Apps Script, que lo manda por correo y lo guarda en la carpeta de Drive.

  Variables de entorno:
    FIREBASE_SERVICE_ACCOUNT  JSON de la cuenta de servicio de Firebase (secreto de GitHub)
    APPS_SCRIPT_URL           dirección de la aplicación web de Apps Script (secreto de GitHub)
    APPS_SCRIPT_TOKEN         clave compartida con Apps Script (secreto de GitHub)
    MES                       opcional, AAAA-MM. Vacío = mes anterior al de hoy
    MODO                      "real" (por defecto) o "prueba" (el correo va solo a la cuenta dueña del script, sin Drive)
    FORZAR                    "true" para reenviar aunque ese mes ya se haya enviado
    RESPALDO_JSON             solo pruebas locales: ruta a un respaldo .json de la app en vez de Firestore
    DRY_RUN                   solo pruebas locales: "1" genera el PDF pero no llama a Apps Script
    CHROME_PATH               ruta a Chrome si no está en un sitio habitual

  Importante: este script no escribe cifras en el registro (los registros de GitHub Actions pueden ser públicos).
*/

const fs = require('fs');
const path = require('path');
const http = require('http');

const MESES = ['Enero', 'Febrero', 'Marzo', 'Abril', 'Mayo', 'Junio', 'Julio', 'Agosto', 'Septiembre', 'Octubre', 'Noviembre', 'Diciembre'];
const MESES_ABR = ['Ene', 'Feb', 'Mar', 'Abr', 'May', 'Jun', 'Jul', 'Ago', 'Sep', 'Oct', 'Nov', 'Dic'];
const ZONA = 'America/Caracas';
const RAIZ = path.resolve(__dirname, '..');
const SALIDA = path.join(RAIZ, 'salida');

const KEY_RES = 'casita_tortuga_v9_reservas';
const KEY_EXP = 'casita_tortuga_v9_gastos_';
const KEY_MIGRADO = 'casita_tortuga_v9_migrado';

const RE_CONFIG_FIREBASE = /<script>\s*window\.CASITA_FIREBASE\s*=[\s\S]*?<\/script>/;

// Los errores esperados (datos mal puestos, clave incorrecta...) se lanzan como excepción y se muestran limpios
class ErrorControlado extends Error {}
function fallar(mensaje) {
  throw new ErrorControlado(mensaje);
}
const dormir = (ms) => new Promise((r) => setTimeout(r, ms));

/* ---------- Mes a informar y nombre del archivo ---------- */
function mesObjetivo(entrada) {
  if (entrada && entrada.trim()) {
    const m = /^(\d{4})-(0[1-9]|1[0-2])$/.exec(entrada.trim());
    if (!m) fallar('El mes debe escribirse AAAA-MM, por ejemplo 2026-12. Recibí: ' + entrada);
    return { year: Number(m[1]), month0: Number(m[2]) - 1 };
  }
  const partes = new Intl.DateTimeFormat('en-CA', { timeZone: ZONA, year: 'numeric', month: '2-digit' }).formatToParts(new Date());
  let year = Number(partes.find((p) => p.type === 'year').value);
  let month0 = Number(partes.find((p) => p.type === 'month').value) - 1;
  month0 -= 1; // el mes que acaba de terminar
  if (month0 < 0) { month0 = 11; year -= 1; }
  return { year, month0 };
}
function nombreArchivo({ year, month0 }) {
  return `Registro_Financiero_MCT_${MESES_ABR[month0]}_${year}.pdf`;
}

/* ---------- Lectura de datos ---------- */
async function leerDatos({ year, month0 }) {
  const ym = `${year}_${String(month0 + 1).padStart(2, '0')}`;

  if (process.env.RESPALDO_JSON) {
    const b = JSON.parse(fs.readFileSync(process.env.RESPALDO_JSON, 'utf8'));
    if (!b || !Array.isArray(b.reservations) || typeof b.expenses !== 'object') fallar('RESPALDO_JSON no tiene el formato de un respaldo de la app.');
    return { reservas: b.reservations, gastos: b.expenses[ym] || null, origen: 'respaldo' };
  }

  const crudo = process.env.FIREBASE_SERVICE_ACCOUNT;
  if (!crudo) fallar('Falta el secreto FIREBASE_SERVICE_ACCOUNT (la llave de cuenta de servicio de Firebase).');
  let credencial;
  try { credencial = JSON.parse(crudo); }
  catch (e) { fallar('FIREBASE_SERVICE_ACCOUNT no es un JSON válido. Pega el contenido completo del archivo descargado de Firebase.'); }
  if (!credencial.private_key || !credencial.client_email) fallar('FIREBASE_SERVICE_ACCOUNT no parece una llave de cuenta de servicio (faltan private_key / client_email).');

  const { initializeApp, cert } = require('firebase-admin/app');
  const { getFirestore } = require('firebase-admin/firestore');
  initializeApp({ credential: cert(credencial) });
  const db = getFirestore();
  const [reservas, gastos] = await Promise.all([db.collection('reservas').get(), db.collection('gastos').doc(ym).get()]);
  return {
    reservas: reservas.docs.map((d) => ({ ...d.data(), id: d.id })),
    gastos: gastos.exists ? gastos.data() : null,
    origen: 'firestore'
  };
}

/* ---------- Chrome y servidor local de la app ---------- */
function buscarChrome() {
  const candidatos = [
    process.env.CHROME_PATH,
    '/usr/bin/google-chrome', '/usr/bin/google-chrome-stable', '/usr/bin/chromium', '/usr/bin/chromium-browser',
    'C:\\Program Files\\Google\\Chrome\\Application\\chrome.exe',
    'C:\\Program Files (x86)\\Google\\Chrome\\Application\\chrome.exe',
    'C:\\Program Files (x86)\\Microsoft\\Edge\\Application\\msedge.exe'
  ].filter(Boolean);
  const hallado = candidatos.find((c) => fs.existsSync(c));
  if (!hallado) fallar('No encuentro Chrome en este equipo. Define CHROME_PATH con su ruta.');
  return hallado;
}

function prepararHtml() {
  const ruta = path.join(RAIZ, 'index.html');
  if (!fs.existsSync(ruta)) fallar('No encuentro index.html en la raíz del repositorio.');
  const html = fs.readFileSync(ruta, 'utf8');
  if (!RE_CONFIG_FIREBASE.test(html)) fallar('No encontré la etiqueta <script>window.CASITA_FIREBASE = …</script> en index.html.');
  // Se abre en modo local: así la app no pide iniciar sesión y usa los datos que le sembramos
  return html.replace(RE_CONFIG_FIREBASE, '<script>window.CASITA_FIREBASE = null;</script>');
}

function servir(html) {
  const servidor = http.createServer((req, res) => {
    const url = req.url.split('?')[0];
    if (url === '/' || url === '/index.html') {
      res.writeHead(200, { 'Content-Type': 'text/html; charset=utf-8', 'Cache-Control': 'no-store' });
      res.end(html);
    } else {
      res.writeHead(404);
      res.end();
    }
  });
  return new Promise((ok) => servidor.listen(0, '127.0.0.1', () => ok(servidor)));
}

/* ---------- Generación del PDF con la propia app ---------- */
async function generarPdf({ year, month0 }, datos, nombre) {
  const puppeteer = require('puppeteer-core');
  const ym = `${year}_${String(month0 + 1).padStart(2, '0')}`;

  const sembrar = { [KEY_RES]: JSON.stringify(datos.reservas), [KEY_MIGRADO]: '1' };
  if (datos.gastos) {
    sembrar[KEY_EXP + ym] = JSON.stringify({ fixed: datos.gastos.fixed, variable: datos.gastos.variable, investments: datos.gastos.investments });
  }

  fs.rmSync(SALIDA, { recursive: true, force: true });
  fs.mkdirSync(SALIDA, { recursive: true });
  const descargas = path.join(SALIDA, '_descarga');
  fs.mkdirSync(descargas, { recursive: true });

  const servidor = await servir(prepararHtml());
  const navegador = await puppeteer.launch({
    executablePath: buscarChrome(),
    headless: true,
    args: ['--no-sandbox', '--disable-dev-shm-usage', '--font-render-hinting=none']
  });
  try {
    const pagina = await navegador.newPage();
    await pagina.setViewport({ width: 1280, height: 900, deviceScaleFactor: 1 });
    const errores = [];
    pagina.on('pageerror', (e) => errores.push(String(e.message || e)));
    // La app marca el día de "hoy" en el calendario. En el informe de un mes ya cerrado ese resaltado
    // caería en un día ajeno al mes, así que se le hace creer que "hoy" es el día 15 del mes siguiente
    // (fuera de la cuadrícula del calendario) y el resultado no depende de la hora en que corra la tarea.
    const hoyFijo = Date.UTC(year, month0 + 1, 15, 12, 0, 0);
    await pagina.evaluateOnNewDocument((datosLocales, ahoraMs) => {
      Object.keys(datosLocales).forEach((k) => localStorage.setItem(k, datosLocales[k]));
      const FechaReal = Date;
      class FechaFija extends FechaReal {
        constructor(...args) { if (args.length === 0) super(ahoraMs); else super(...args); }
        static now() { return ahoraMs; }
      }
      window.Date = FechaFija;
    }, sembrar, hoyFijo);

    await pagina.goto(`http://127.0.0.1:${servidor.address().port}/index.html`, { waitUntil: 'networkidle0', timeout: 90000 });

    // La app y sus librerías (Tailwind, html-to-image, jsPDF) vienen de internet: se espera a que estén listas
    await pagina.waitForFunction(() => {
      const raiz = document.getElementById('dashboardRoot');
      return !!(raiz && window.jspdf && window.htmlToImage && getComputedStyle(raiz).maxWidth !== 'none');
    }, { timeout: 60000 }).catch(() => fallar('La app no terminó de cargar sus librerías (¿falló el acceso a internet o a algún CDN?).'));
    await dormir(1500);

    // Ir al mes pedido
    await pagina.evaluate((y, m) => {
      document.getElementById('yearInput').value = String(y);
      const sel = document.getElementById('monthSelect');
      sel.value = String(m);
      sel.dispatchEvent(new Event('change', { bubbles: true }));
    }, year, month0);
    await dormir(1200);
    const etiqueta = `${MESES[month0]} ${year}`;
    const enPantalla = await pagina.evaluate(() => document.body.innerText);
    if (!enPantalla.includes(etiqueta)) fallar(`La app no cambió al mes ${etiqueta}.`);

    const resumen = await pagina.evaluate(() => {
      const t = (id) => { const e = document.getElementById(id); return e ? e.textContent.replace(/\s+/g, ' ').trim() : ''; };
      return {
        cobrado: t('summaryIncomeTotal'),
        porCobrarGalapagos: t('resRemainingGalapagos'),
        porCobrarCarey: t('resRemainingCarey'),
        gastosFijos: t('legendFixedAmount'),
        gastosVariables: t('legendVariableAmount'),
        inversion: t('legendInvestAmount'),
        balanceNeto: t('legendBalanceAmount'),
        noches: t('goalNights')
      };
    });

    // Pulsar "Descargar PDF" y recoger el archivo
    const cdp = await pagina.createCDPSession();
    await cdp.send('Browser.setDownloadBehavior', { behavior: 'allow', downloadPath: descargas });
    await pagina.evaluate(() => document.getElementById('exportPdfBtn').click());

    let descargado = null;
    for (let i = 0; i < 180 && !descargado; i++) {
      await dormir(500);
      const archivos = fs.readdirSync(descargas);
      if (archivos.some((a) => a.endsWith('.crdownload'))) continue;
      descargado = archivos.find((a) => a.toLowerCase().endsWith('.pdf')) || null;
    }
    if (!descargado) fallar('La app no llegó a descargar el PDF. Errores de la página: ' + (errores.join(' | ') || 'ninguno'));

    const destino = path.join(SALIDA, nombre);
    fs.renameSync(path.join(descargas, descargado), destino);
    fs.rmSync(descargas, { recursive: true, force: true });

    const buf = fs.readFileSync(destino);
    if (buf.slice(0, 5).toString('latin1') !== '%PDF-') fallar('El archivo descargado no es un PDF válido.');
    if (buf.length < 30 * 1024) fallar('El PDF salió demasiado pequeño (' + buf.length + ' bytes); probablemente vacío.');
    return { ruta: destino, bytes: buf.length, resumen, erroresPagina: errores };
  } finally {
    await navegador.close().catch(() => {});
    servidor.close();
  }
}

/* ---------- Envío a Apps Script ---------- */
async function enviarAAppsScript(carga) {
  const url = process.env.APPS_SCRIPT_URL;
  const token = process.env.APPS_SCRIPT_TOKEN;
  if (!url) fallar('Falta el secreto APPS_SCRIPT_URL.');
  if (!token) fallar('Falta el secreto APPS_SCRIPT_TOKEN.');

  let ultimoError = null;
  for (let intento = 1; intento <= 3; intento++) {
    try {
      const resp = await fetch(url, {
        method: 'POST',
        headers: { 'Content-Type': 'text/plain;charset=utf-8' },
        body: JSON.stringify({ ...carga, token }),
        redirect: 'follow'
      });
      const texto = await resp.text();
      let json;
      try { json = JSON.parse(texto); }
      catch (e) { fallar('Apps Script no devolvió JSON (HTTP ' + resp.status + '). ¿La implementación está como "Cualquier persona"? Respuesta: ' + texto.slice(0, 160).replace(/\s+/g, ' ')); }
      if (!json.ok) fallar('Apps Script rechazó la petición: ' + json.error);
      return json;
    } catch (e) {
      if (e instanceof ErrorControlado) throw e; // respuesta del servidor: no tiene sentido reintentar
      ultimoError = e;
      console.warn(`Intento ${intento} de 3 falló por red (${e.message}).`);
      await dormir(5000 * intento);
    }
  }
  fallar('No se pudo contactar con Apps Script: ' + (ultimoError && ultimoError.message));
}

/* ---------- Principal ---------- */
(async () => {
  const objetivo = mesObjetivo(process.env.MES);
  const nombre = nombreArchivo(objetivo);
  const etiqueta = `${MESES[objetivo.month0]} ${objetivo.year}`;
  const modo = (process.env.MODO || 'real').toLowerCase();
  if (modo !== 'real' && modo !== 'prueba') fallar('MODO debe ser "real" o "prueba".');
  console.log(`Mes a informar: ${etiqueta} | archivo: ${nombre} | modo: ${modo}`);
  const soloGenerar = process.env.DRY_RUN === '1' || process.env.DRY_RUN === 'true';
  if (!soloGenerar) { // se avisa ya, antes de perder tiempo generando el PDF
    if (!process.env.APPS_SCRIPT_URL) fallar('Falta el secreto APPS_SCRIPT_URL.');
    if (!process.env.APPS_SCRIPT_TOKEN) fallar('Falta el secreto APPS_SCRIPT_TOKEN.');
  }

  const datos = await leerDatos(objetivo);
  const periodo = `${objetivo.year}-${String(objetivo.month0 + 1).padStart(2, '0')}`;
  const reservasMes = datos.reservas.filter((r) => String(r.checkIn || '').slice(0, 7) === periodo).length;
  console.log(`Datos leídos de ${datos.origen}: ${datos.reservas.length} reservas en total, ${reservasMes} con entrada en ${etiqueta}.`);

  const pdf = await generarPdf(objetivo, datos, nombre);
  console.log(`PDF generado: ${nombre} (${Math.round(pdf.bytes / 1024)} KB).`);
  if (pdf.erroresPagina.length) console.warn('Avisos de la página durante la generación: ' + pdf.erroresPagina.length);

  if (soloGenerar) {
    fs.writeFileSync(path.join(SALIDA, 'resumen.json'), JSON.stringify({ nombre, etiqueta, reservasMes, resumen: pdf.resumen }, null, 2));
    console.log('DRY_RUN: no se envía nada. PDF en ' + pdf.ruta);
    return;
  }

  const respuesta = await enviarAAppsScript({
    filename: nombre,
    mes: etiqueta,
    modo,
    force: String(process.env.FORZAR || '').toLowerCase() === 'true',
    reservasMes,
    resumen: pdf.resumen,
    pdfBase64: fs.readFileSync(pdf.ruta).toString('base64')
  });
  if (respuesta.omitido) console.log('Omitido: ' + (respuesta.mensaje || 'ese mes ya se había enviado.'));
  else console.log('Enviado correctamente' + (respuesta.modo === 'prueba' ? ' (solo prueba, a la cuenta dueña del script)' : ' a los destinatarios y subido a Drive') + '.');
  fs.rmSync(SALIDA, { recursive: true, force: true }); // no deja el PDF en el equipo del ejecutor
})().catch((e) => {
  console.error(e instanceof ErrorControlado ? 'ERROR: ' + e.message : 'ERROR inesperado: ' + (e && e.stack ? e.stack : e));
  process.exitCode = 1;
});
