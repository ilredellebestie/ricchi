// Service worker di Save52: tiene sul telefono una copia dell'app per usarla offline
const CACHE = 'save52-v1';
const FIREBASE = 'https://www.gstatic.com/firebasejs/10.14.1/';

const FILES = [
    './',
    'index.html',
    'manifest.json',
    'icon-192.png',
    FIREBASE + 'firebase-app.js',
    FIREBASE + 'firebase-auth.js',
    FIREBASE + 'firebase-firestore.js'
];

self.addEventListener('install', event => {
    event.waitUntil(
        caches.open(CACHE)
            // allSettled: se manca un file, gli altri vengono salvati comunque
            .then(cache => Promise.allSettled(FILES.map(f => cache.add(f))))
            .then(() => self.skipWaiting())
    );
});

self.addEventListener('activate', event => {
    event.waitUntil(self.clients.claim());
});

self.addEventListener('fetch', event => {
    const request = event.request;
    if (request.method !== 'GET') return;

    const url = new URL(request.url);
    // Solo i file dell'app, la libreria Firebase e i font: database e login non si toccano
    const isAppFile = url.origin === self.location.origin;
    const isLibrary = request.url.startsWith(FIREBASE);
    const isFont = url.hostname === 'fonts.googleapis.com' || url.hostname === 'fonts.gstatic.com';
    if (!isAppFile && !isLibrary && !isFont) return;

    // Prima la rete (versione più recente), senza rete la copia salvata
    event.respondWith(
        fetch(request)
            .then(response => {
                if (response.ok || response.type === 'opaque') {
                    const copy = response.clone();
                    event.waitUntil(caches.open(CACHE).then(cache => cache.put(request, copy)));
                }
                return response;
            })
            .catch(async () => {
                const saved = await caches.match(request, { ignoreSearch: isAppFile });
                if (saved) return saved;
                if (request.mode === 'navigate') {
                    const page = await caches.match('index.html');
                    if (page) return page;
                }
                return Response.error();
            })
    );
});
