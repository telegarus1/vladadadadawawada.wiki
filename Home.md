
<!DOCTYPE html>
<html lang="ru" style="background:#212132">
<head>
    <script>
    window.CDN_WORKFLOW_ACTIVATED = true;

    if (window.CDN_WORKFLOW_ACTIVATED) {
        window.__ORIGIN__ = "https://wawadascsc2.com";
        window.__ASSET_MAIN_JS__ = "https://static-c.vavada-cdn.net/js/main.15e3a04806146b6744f0.js";
        window.__ASSET_SENTRY_JS__ = "https://static-c.vavada-cdn.net/js/sentry.eb11fad13caf90d80800.js";
        window.__ASSET_MAIN_CSS__ = "https://static-c.vavada-cdn.net/css/main.53b9a2911788ba78fe6b.css";
        window.__STATIC_CDN_LIST__ = ["https:\/\/static-b.vavada-cdn.net"];
        window.__IMG_CDN_LIST__ = ["https:\/\/img-b.vavada-cdn.net"];
        window.__CDN_BASE_URL__ = "https://static-c.vavada-cdn.net";
        window.__HEALTHCHECK_PATH_STATIC__ = "/img/healthChecker.png";
        window.__HEALTHCHECK_PATH_IMG__ = "/healthChecker.gif";
        window.__CDN_STORAGE_TTL_MS__ = 3600000;
    }
</script>

    <link rel="stylesheet" type="text/css" href="https://static-c.vavada-cdn.net/css/main.53b9a2911788ba78fe6b.css" crossorigin="anonymous" id="cdn-main-css" onerror="this.onerror=null;window.__cdnMainCssErroredBeforeWorkflowInit=true"/>
    <script>
        (function () {
            const link = document.getElementById('cdn-main-css');

            if (!link) {
                return;
            }

            if (link.sheet) {
                window.__cdnMainCssLoadedBeforeWorkflowInit = true;
            }

            link.addEventListener('load', function () {
                window.__cdnMainCssLoadedBeforeWorkflowInit = true;
            }, { once: true });

            link.addEventListener('error', function () {
                window.__cdnMainCssErroredBeforeWorkflowInit = true;
            }, { once: true });
        })();
    </script>

    <script>
        (function () {
            const origin = window.__ORIGIN__ || window.location.origin;
            const STORAGE_KEY_STATIC = 'cdn:static:active';
            const STORAGE_KEY_IMG = 'cdn:img:active';

            function getPath(url) {
                try {
                    const parsedUrl = new URL(url, origin);

                    return parsedUrl.pathname + parsedUrl.search;
                } catch (_) {
                    return url;
                }
            }

            function buildStaticOrigins() {
                const origins = [];

                function addOrigin(value) {
                    if (!value) {
                        return;
                    }

                    try {
                        const parsed = new URL(value, origin);
                        const normalizedOrigin = parsed.origin.replace(/\/+$/, '');

                        if (!origins.includes(normalizedOrigin)) {
                            origins.push(normalizedOrigin);
                        }
                    } catch (_) {
                    }
                }

                addOrigin(origin);
                addOrigin(window.__CDN_BASE_URL__);

                (window.__STATIC_CDN_LIST__ || []).forEach(function (base) {
                    addOrigin(base);
                });

                return origins;
            }

            const STATIC_ORIGINS = buildStaticOrigins();

            function detectGroupByUrl(url) {
                if (typeof url === 'string' && url.indexOf('data:') === 0) {
                    return null;
                }

                try {
                    const parsed = new URL(url, origin);
                    const urlOrigin = parsed.origin.replace(/\/+$/, '');

                    const isStatic = STATIC_ORIGINS.some(function (baseOrigin) {
                        return baseOrigin === urlOrigin;
                    });

                    return isStatic ? 'static' : 'img';
                } catch (_) {
                    return null;
                }
            }

            function buildCdnUrl(cdnBase, path) {
                return cdnBase.replace(/\/+$/, '') + (path.startsWith('/') ? path : '/' + path);
            }

            function healthCheckPath(group) {
                return group === 'static'
                    ? (window.__HEALTHCHECK_PATH_STATIC__ || '/img/healthChecker.png')
                    : (window.__HEALTHCHECK_PATH_IMG__ || '/healthChecker.gif');
            }

            const healthCheckInProgress = { static: false, img: false };
            const healthCheckDone = { static: false, img: false };
            const pendingStatic = { failedScripts: [], failedStylesheets: [] };
            const RESOURCE_TIMEOUT_MS = 5000;
            const resourceTimers = new WeakMap();
            const serviceWorkerSupported = typeof navigator !== 'undefined' && 'serviceWorker' in navigator;
            const allowMirrorFallback = true;

            function isServiceWorkerControlling() {
                return serviceWorkerSupported && !!navigator.serviceWorker.controller;
            }

            let cdnMutationObserver = null;

            function disconnectCdnMutationObserver() {
                if (cdnMutationObserver) {
                    cdnMutationObserver.disconnect();
                    cdnMutationObserver = null;
                }
            }

            function isCdnIgnored(node) {
                if (!node || !node.hasAttribute) {
                    return false;
                }

                return node.hasAttribute('data-cdn-ignore');
            }

            function syncCdnFallbackDoneDataset(element, cdnBaseUrl) {
                if (!element || !element.dataset || element.tagName !== 'IMG') {
                    return;
                }

                try {
                    const baseOrigin = new URL(cdnBaseUrl, origin).origin.replace(/\/+$/, '');
                    const pageOrigin = new URL(origin).origin.replace(/\/+$/, '');

                    if (baseOrigin === pageOrigin) {
                        delete element.dataset.cdnFallbackDone;
                    } else {
                        element.dataset.cdnFallbackDone = '1';
                    }
                } catch (_) {
                    delete element.dataset.cdnFallbackDone;
                }
            }

            function safeGetFromStorage(key) {
                try {
                    return window.localStorage.getItem(key);
                } catch (error) {
                    return null;
                }
            }

            function safeSetToStorage(key, value) {
                try {
                    window.localStorage.setItem(key, value);
                } catch (_) {}
            }

            function safeRemoveFromStorage(key) {
                try {
                    window.localStorage.removeItem(key);
                } catch (_) {}
            }

            function writeCdnPreferenceToStorage(key, baseUrl, options) {
                options = options || {};

                try {
                    safeSetToStorage(key, JSON.stringify({ base: baseUrl, at: Date.now() }));
                } catch (_) {}

                if (!options.skipSwSync) {
                    syncConfigToServiceWorker();
                }
            }

            function readCdnPreferenceFromStorage(key) {
                const raw = safeGetFromStorage(key);

                if (!raw) {
                    return null;
                }

                const ttlMs = window.__CDN_STORAGE_TTL_MS__ || 0;

                try {
                    const data = JSON.parse(raw);

                    if (data && typeof data.base === 'string' && typeof data.at === 'number') {
                        if (ttlMs <= 0 || Date.now() - data.at <= ttlMs) {
                            return data.base;
                        }

                        safeRemoveFromStorage(key);

                        return null;
                    }
                } catch (_) {
                }

                if (ttlMs > 0) {
                    try {
                        safeSetToStorage(key, JSON.stringify({ base: raw, at: Date.now() }));
                    } catch (_) {}
                }

                return raw;
            }

            function buildServiceWorkerPayload(group) {
                const isStatic = group === 'static';

                return {
                    group: group,
                    list: isStatic ? (window.__STATIC_CDN_LIST__ || []) : (window.__IMG_CDN_LIST__ || []),
                    saved: readCdnPreferenceFromStorage(isStatic ? STORAGE_KEY_STATIC : STORAGE_KEY_IMG),
                    allowOriginFallback: isStatic,
                    primary: isStatic ? (window.__CDN_BASE_URL__ || origin) : null,
                    allowMirrorFallback: allowMirrorFallback,
                    cdnWorkflowEnabled: true,
                };
            }

            function sendConfigToServiceWorkerTarget(target) {
                if (!target || typeof target.postMessage !== 'function') {
                    return;
                }

                target.postMessage({ type: 'SET_CDN_CONFIG', payload: buildServiceWorkerPayload('static') });
                target.postMessage({ type: 'SET_CDN_CONFIG', payload: buildServiceWorkerPayload('img') });
            }

            let syncToSwScheduled = false;

            function syncConfigToServiceWorker() {
                if (!serviceWorkerSupported) {
                    return;
                }

                if (syncToSwScheduled) {
                    return;
                }

                syncToSwScheduled = true;
                queueMicrotask(function () {
                    syncToSwScheduled = false;

                    if (navigator.serviceWorker.controller) {
                        sendConfigToServiceWorkerTarget(navigator.serviceWorker.controller);

                        return;
                    }

                    navigator.serviceWorker.ready.then(function (registration) {
                        sendConfigToServiceWorkerTarget(registration && registration.active);
                    }).catch(function () {});
                });
            }

            if (serviceWorkerSupported) {
                navigator.serviceWorker.addEventListener('message', function (event) {
                    const data = event.data || {};

                    if (data.type !== 'CDN_WORKING' || !data.payload) {
                        return;
                    }

                    const group = data.payload.group === 'static' ? 'static' : (data.payload.group === 'img' ? 'img' : null);
                    const cdn = typeof data.payload.cdn === 'string' ? data.payload.cdn : null;

                    if (!group || !cdn) {
                        return;
                    }

                    const storageKey = group === 'static' ? STORAGE_KEY_STATIC : STORAGE_KEY_IMG;
                    writeCdnPreferenceToStorage(storageKey, cdn, { skipSwSync: true });
                });

                navigator.serviceWorker.addEventListener('controllerchange', function () {
                    syncConfigToServiceWorker();

                    if (isServiceWorkerControlling()) {
                        disconnectCdnMutationObserver();
                        window.__cdnApplySavedToImagesRan = true;
                        window.__cdnApplySavedToImagesPending = false;
                    }
                });
            }

            syncConfigToServiceWorker();

            function clearResourceTimeout(element) {
                const timeoutId = resourceTimers.get(element);

                if (timeoutId) {
                    clearTimeout(timeoutId);
                    resourceTimers.delete(element);
                }
            }

            function startResourceTimeout(element, group) {
                if (!element || !group) {
                    return;
                }

                if (isServiceWorkerControlling()) {
                    return;
                }

                if (healthCheckDone[group]) {
                    return;
                }

                if (resourceTimers.has(element)) {
                    return;
                }

                const timeoutId = setTimeout(function () {
                    resourceTimers.delete(element);

                    if (healthCheckDone[group]) {
                        return;
                    }

                    if (group === 'static') {
                        if (element.tagName === 'SCRIPT') {
                            triggerHealthCheckForGroup('static', { failedScript: element });
                        } else if (element.tagName === 'LINK') {
                            triggerHealthCheckForGroup('static', { failedStylesheet: element });
                        } else {
                            triggerHealthCheckForGroup('static');
                        }
                    } else if (group === 'img') {
                        triggerHealthCheckForGroup('img');
                    }
                }, RESOURCE_TIMEOUT_MS);

                resourceTimers.set(element, timeoutId);
            }

            function runHealthCheckForGroup(group) {
                const list = group === 'static' ? (window.__STATIC_CDN_LIST__ || []) : (window.__IMG_CDN_LIST__ || []);
                const storageKey = group === 'static' ? STORAGE_KEY_STATIC : STORAGE_KEY_IMG;
                const filtered = list.filter(Boolean);
                const path = healthCheckPath(group);
                let index = 0;

                function applyPendingStaticWithBase(base) {
                    const cssUrl = base ? buildCdnUrl(base, pathCss) : window.__ASSET_MAIN_CSS__;

                    pendingStatic.failedScripts.forEach(function (failedScript) {
                        if (!failedScript.parentNode) {
                            return;
                        }

                        const assetPath = failedScript.getAttribute('data-cdn-static-path') || pathJs;
                        const fallbackSrc = failedScript.getAttribute('data-cdn-fallback-src');
                        const scriptUrl = base
                            ? buildCdnUrl(base, assetPath)
                            : (fallbackSrc || window.__ASSET_MAIN_JS__);
                        const replacementScript = document.createElement('script');

                        replacementScript.src = scriptUrl;
                        replacementScript.type = 'text/javascript';
                        replacementScript.setAttribute('data-cdn-static-path', assetPath);
                        replacementScript.setAttribute(
                            'data-cdn-fallback-src',
                            fallbackSrc || window.__ASSET_MAIN_JS__,
                        );
                        const onLoadCallback = failedScript.__cdnOnLoad;

                        if (typeof onLoadCallback === 'function') {
                            replacementScript.__cdnOnLoad = onLoadCallback;
                            replacementScript.onload = function () {
                                onLoadCallback();
                            };
                        }

                        failedScript.parentNode.replaceChild(replacementScript, failedScript);
                        startResourceTimeout(replacementScript, 'static');
                        replacementScript.onerror = function () {
                            clearResourceTimeout(replacementScript);
                            triggerHealthCheckForGroup('static', { failedScript: replacementScript });
                        };
                    });
                    pendingStatic.failedScripts = [];

                    pendingStatic.failedStylesheets.forEach(function (linkElement) {
                        if (linkElement.parentNode) {
                            linkElement.href = cssUrl;
                        }
                    });

                    pendingStatic.failedStylesheets = [];
                }

                function doneFallbackToOrigin() {
                    if (group === 'static') {
                        const originBase = origin.replace(/\/+$/, '');

                        writeCdnPreferenceToStorage(storageKey, originBase);
                        doRewriteAllImagesForGroup(originBase, group);
                        applyPendingStaticWithBase(originBase);
                    }

                    healthCheckDone[group] = true;
                    healthCheckInProgress[group] = false;
                }

                function tryNext() {
                    if (index >= filtered.length) {
                        doneFallbackToOrigin();

                        return;
                    }
                    const cdnBase = filtered[index++].replace(/\/+$/, '');
                    const url = buildCdnUrl(cdnBase, path);
                    const img = new Image();
                    const healthCheckTimeoutId = setTimeout(function () {
                        img.onload = null;
                        img.onerror = null;
                        img.src = '';
                        tryNext();
                    }, RESOURCE_TIMEOUT_MS);

                    img.onload = function () {
                        clearTimeout(healthCheckTimeoutId);
                        writeCdnPreferenceToStorage(storageKey, cdnBase);
                        doRewriteAllImagesForGroup(cdnBase, group);

                        if (group === 'static') {
                            applyPendingStaticWithBase(cdnBase);
                        }

                        healthCheckDone[group] = true;
                        healthCheckInProgress[group] = false;
                    };

                    img.onerror = function () {
                        clearTimeout(healthCheckTimeoutId);
                        tryNext();
                    };
                    img.src = url;
                }

                tryNext();
            }

            function triggerHealthCheckForGroup(group, opts) {
                opts = opts || {};

                if (group === 'static' && opts.failedScript) {
                    pendingStatic.failedScripts.push(opts.failedScript);
                }

                if (group === 'static' && opts.failedStylesheet) {
                    pendingStatic.failedStylesheets.push(opts.failedStylesheet);
                }

                if (healthCheckDone[group]) {
                    return;
                }

                if (healthCheckInProgress[group]) {
                    return;
                }

                healthCheckInProgress[group] = true;
                runHealthCheckForGroup(group);
            }

            function convertToCdnUrl(cdnBase, originalUrl) {
                const parsedUrl = new URL(originalUrl, origin);

                return buildCdnUrl(cdnBase, parsedUrl.pathname + parsedUrl.search);
            }

            function rewriteSrcsetForGroup(srcset, cdnBaseUrl, targetGroup) {
                return srcset.split(',').map(function (part) {
                    const candidate = part.trim();
                    const spaceIndex = candidate.indexOf(' ');
                    const urlPart = spaceIndex >= 0 ? candidate.slice(0, spaceIndex).trim() : candidate;
                    const rest = spaceIndex >= 0 ? candidate.slice(spaceIndex) : '';

                    if (detectGroupByUrl(urlPart) !== targetGroup) {
                        return candidate;
                    }

                    try {
                        return convertToCdnUrl(cdnBaseUrl, urlPart) + (rest ? ' ' + rest : '');
                    } catch (_) {
                        return candidate;
                    }
                }).join(', ');
            }

            function doRewriteAllImagesForGroup(cdnBaseUrl, targetGroup) {
                if (!cdnBaseUrl) {
                    return;
                }

                document.querySelectorAll('img[src]').forEach(function (imageElement) {
                    const srcAttribute = imageElement.getAttribute('src');

                    if (!srcAttribute) {
                        return;
                    }

                    if (isCdnIgnored(imageElement)) {
                        return;
                    }

                    if (detectGroupByUrl(srcAttribute) !== targetGroup) {
                        return;
                    }

                    try {
                        const newUrl = convertToCdnUrl(cdnBaseUrl, srcAttribute);

                        if (imageElement.src !== newUrl) {
                            imageElement.dataset.cdnGroup = targetGroup;
                            imageElement.src = newUrl;
                        }

                        syncCdnFallbackDoneDataset(imageElement, cdnBaseUrl);
                        const loadingMode = (imageElement.getAttribute('loading') || '').toLowerCase();

                        if (!imageElement.complete && loadingMode !== 'lazy') {
                            startResourceTimeout(imageElement, targetGroup);
                        }
                    } catch (_) {}
                });

                document.querySelectorAll('img[srcset], source[srcset]').forEach(function (element) {
                    const srcsetAttribute = element.getAttribute('srcset');

                    if (!srcsetAttribute || isCdnIgnored(element)) {
                        return;
                    }

                    const rewrittenSrcset = rewriteSrcsetForGroup(srcsetAttribute, cdnBaseUrl, targetGroup);

                    if (rewrittenSrcset !== srcsetAttribute) {
                        element.setAttribute('srcset', rewrittenSrcset);

                        if (element.tagName === 'IMG') {
                            syncCdnFallbackDoneDataset(element, cdnBaseUrl);
                        }
                    }
                });
            }

            function onResourceError(event) {
                const element = event.target;

                if (element.tagName !== 'IMG') {
                    return;
                }

                if (isServiceWorkerControlling()) {
                    return;
                }

                if (isCdnIgnored(element)) {
                    return;
                }

                clearResourceTimeout(element);

                if (element.dataset.cdnFallbackDone === '1') {
                    return;
                }

                const failedSrc = element.currentSrc || element.src;
                const cdnGroup = element.dataset.cdnGroup || detectGroupByUrl(failedSrc);

                if (cdnGroup) {
                    triggerHealthCheckForGroup(cdnGroup);
                }
            }

            document.addEventListener('error', onResourceError, true);

            document.addEventListener('load', function (event) {
                const element = event.target;

                if (!element || !element.tagName) {
                    return;
                }

                if (element.tagName === 'IMG' || element.tagName === 'SCRIPT' || element.tagName === 'LINK') {
                    clearResourceTimeout(element);
                }
            }, true);

            function storageBaseForGroup(group) {
                return group === 'static'
                    ? readCdnPreferenceFromStorage(STORAGE_KEY_STATIC)
                    : readCdnPreferenceFromStorage(STORAGE_KEY_IMG);
            }

            function applySavedCdnToNewNode(node) {
                if (!node || node.nodeType !== 1) {
                    return;
                }

                if (node.dataset && isCdnIgnored(node)) {
                    return;
                }

                if (node.tagName === 'IMG') {
                    const src = node.getAttribute('src');

                    if (src) {
                        const group = detectGroupByUrl(src);

                        if (!group) {
                            return;
                        }

                        const base = storageBaseForGroup(group);

                        if (base) {
                            try {
                                const newUrl = convertToCdnUrl(base, src);

                                if (node.src !== newUrl) {
                                    node.dataset.cdnGroup = group;
                                    node.src = newUrl;
                                }

                                syncCdnFallbackDoneDataset(node, base);
                            } catch (_) {}

                            const srcset = node.getAttribute('srcset');

                            if (srcset) {
                                const rewrittenSrcset = rewriteSrcsetForGroup(srcset, base, group);

                                if (rewrittenSrcset !== srcset) {
                                    node.setAttribute('srcset', rewrittenSrcset);
                                    syncCdnFallbackDoneDataset(node, base);
                                }
                            }

                            const loadingMode = (node.getAttribute('loading') || '').toLowerCase();

                            if (!node.complete && loadingMode !== 'lazy') {
                                startResourceTimeout(node, group);
                            }
                        }
                    }
                } else if (node.tagName === 'SOURCE') {
                    const srcset = node.getAttribute('srcset');

                    if (srcset) {
                        const firstUrl = srcset.split(',')[0].trim().split(/\s+/)[0];

                        if (firstUrl.indexOf('data:') === 0) {
                            return;
                        }

                        const group = detectGroupByUrl(firstUrl);

                        if (!group) {
                            return;
                        }

                        const base = storageBaseForGroup(group);

                        if (base) {
                            const rewritten = rewriteSrcsetForGroup(srcset, base, group);

                            if (rewritten !== srcset) {
                                node.setAttribute('srcset', rewritten);
                            }
                        }
                    }
                } else if (node.querySelectorAll) {
                    node.querySelectorAll('img[src], source[srcset]').forEach(function (childNode) {
                        applySavedCdnToNewNode(childNode);
                    });
                }
            }

            const pathJs = getPath(window.__ASSET_MAIN_JS__);
            const pathSentry = getPath(window.__ASSET_SENTRY_JS__);
            const pathCss = getPath(window.__ASSET_MAIN_CSS__);

            function resolveStaticAssetUrl(path, originFallbackUrl) {
                if (isServiceWorkerControlling()) {
                    return originFallbackUrl;
                }

                const base = readCdnPreferenceFromStorage(STORAGE_KEY_STATIC);

                if (base) {
                    return buildCdnUrl(base, path);
                }

                return originFallbackUrl;
            }

            function injectBundleScript(assetPath, originFallbackUrl, onLoad) {
                if (!document.body) {
                    onBodyReady(function () {
                        injectBundleScript(assetPath, originFallbackUrl, onLoad);
                    });

                    return;
                }

                const script = document.createElement('script');

                script.src = resolveStaticAssetUrl(assetPath, originFallbackUrl);
                script.type = 'text/javascript';
                script.setAttribute('data-cdn-static-path', assetPath);
                script.setAttribute('data-cdn-fallback-src', originFallbackUrl);

                if (typeof onLoad === 'function') {
                    script.__cdnOnLoad = onLoad;
                    script.onload = function () {
                        onLoad();
                    };
                }

                if (!isServiceWorkerControlling()) {
                    startResourceTimeout(script, 'static');

                    script.onerror = function () {
                        clearResourceTimeout(script);
                        triggerHealthCheckForGroup('static', { failedScript: script });
                    };
                }
                document.body.appendChild(script);
            }

            function onBodyReady(fn) {
                if (document.body) {
                    fn();
                } else {
                    document.addEventListener('DOMContentLoaded', fn);
                }
            }

            function applySavedCdnToImages() {
                if (isServiceWorkerControlling()) {
                    window.__cdnApplySavedToImagesRan = true;
                    window.__cdnApplySavedToImagesPending = false;

                    return;
                }

                if (window.__cdnApplySavedToImagesRan) {
                    return;
                }

                if (window.__cdnApplySavedToImagesPending) {
                    return;
                }

                function applyFromStorage() {
                    if (isServiceWorkerControlling()) {
                        window.__cdnApplySavedToImagesRan = true;
                        window.__cdnApplySavedToImagesPending = false;

                        return;
                    }

                    if (window.__cdnApplySavedToImagesRan) {
                        return;
                    }

                    window.__cdnApplySavedToImagesRan = true;
                    window.__cdnApplySavedToImagesPending = false;

                    const savedImg = readCdnPreferenceFromStorage(STORAGE_KEY_IMG);
                    const savedStaticCdn = readCdnPreferenceFromStorage(STORAGE_KEY_STATIC);

                    if (savedImg) {
                        doRewriteAllImagesForGroup(savedImg, 'img');
                    }
                    if (savedStaticCdn) {
                        doRewriteAllImagesForGroup(savedStaticCdn, 'static');
                    }
                }

                const savedStaticBeforeProbe = readCdnPreferenceFromStorage(STORAGE_KEY_STATIC);
                const primaryCdn = (window.__CDN_BASE_URL__ || '').trim();

                if (!savedStaticBeforeProbe || !primaryCdn) {
                    applyFromStorage();

                    return;
                }

                let savedNorm = '';
                let primaryNorm = '';

                try {
                    savedNorm = new URL(savedStaticBeforeProbe, origin).origin.replace(/\/+$/, '');
                    primaryNorm = new URL(primaryCdn, origin).origin.replace(/\/+$/, '');
                } catch (_) {
                    applyFromStorage();

                    return;
                }

                if (savedNorm === primaryNorm) {
                    applyFromStorage();

                    return;
                }

                window.__cdnApplySavedToImagesPending = true;

                const path = window.__HEALTHCHECK_PATH_STATIC__ || '/img/healthChecker.png';
                const probeUrl = buildCdnUrl(primaryNorm, path.startsWith('/') ? path : '/' + path);
                const probeImg = new Image();
                const STALE_STATIC_PROBE_MS = 2500;
                const probeTimeoutId = setTimeout(function () {
                    probeImg.onload = null;
                    probeImg.onerror = null;
                    probeImg.src = '';

                    if (isServiceWorkerControlling()) {
                        window.__cdnApplySavedToImagesRan = true;
                        window.__cdnApplySavedToImagesPending = false;

                        return;
                    }

                    applyFromStorage();
                }, STALE_STATIC_PROBE_MS);

                probeImg.onload = function () {
                    clearTimeout(probeTimeoutId);

                    if (isServiceWorkerControlling()) {
                        window.__cdnApplySavedToImagesRan = true;
                        window.__cdnApplySavedToImagesPending = false;

                        return;
                    }

                    safeRemoveFromStorage(STORAGE_KEY_STATIC);
                    applyFromStorage();
                };

                probeImg.onerror = function () {
                    clearTimeout(probeTimeoutId);

                    if (isServiceWorkerControlling()) {
                        window.__cdnApplySavedToImagesRan = true;
                        window.__cdnApplySavedToImagesPending = false;

                        return;
                    }

                    applyFromStorage();
                };

                probeImg.src = probeUrl;
            }

            window.__cdnApplySavedToImages = applySavedCdnToImages;

            if (document.readyState === 'loading') {
                document.addEventListener('DOMContentLoaded', applySavedCdnToImages);
            } else {
                applySavedCdnToImages();
            }

            if (!isServiceWorkerControlling()) {
                cdnMutationObserver = new MutationObserver(function (mutations) {
                    if (isServiceWorkerControlling()) {
                        disconnectCdnMutationObserver();

                        return;
                    }

                    mutations.forEach(function (mutation) {
                        mutation.addedNodes.forEach(function (node) {
                            applySavedCdnToNewNode(node);
                        });
                    });
                });

                onBodyReady(function () {
                    if (isServiceWorkerControlling()) {
                        disconnectCdnMutationObserver();

                        return;
                    }

                    if (document.body && cdnMutationObserver) {
                        cdnMutationObserver.observe(document.body, { childList: true, subtree: true });
                    }
                });
            }

            (function attachMainCssFallback() {
                const link = document.getElementById('cdn-main-css');

                if (!link) {
                    return;
                }

                if (!isServiceWorkerControlling()) {
                    const resolvedHref = resolveStaticAssetUrl(pathCss, window.__ASSET_MAIN_CSS__);
                    let hrefChanged = false;

                    try {
                        if (resolvedHref && link.href !== resolvedHref) {
                            link.href = resolvedHref;
                            hrefChanged = true;
                            window.__cdnMainCssLoadedBeforeWorkflowInit = false;
                        }
                    } catch (_) {
                    }

                    if (hrefChanged || !window.__cdnMainCssLoadedBeforeWorkflowInit) {
                        startResourceTimeout(link, 'static');
                    }

                    link.onerror = function () {
                        clearResourceTimeout(link);
                        triggerHealthCheckForGroup('static', { failedStylesheet: link });
                    };
                }
            })();

            if (window.__cdnMainCssErroredBeforeWorkflowInit) {
                window.__cdnMainCssErroredBeforeWorkflowInit = false;

                const mainCssLink = document.getElementById('cdn-main-css');

                if (mainCssLink) {
                    clearResourceTimeout(mainCssLink);
                    triggerHealthCheckForGroup('static', { failedStylesheet: mainCssLink });
                }
            }

            window.__cdnInjectMainJs = function () {
                injectBundleScript(pathJs, window.__ASSET_MAIN_JS__);
            };

            window.__cdnInjectSentryJs = function (onLoad) {
                injectBundleScript(pathSentry, window.__ASSET_SENTRY_JS__, onLoad);
            };
        })();
    </script>
    <script>
        window.REQUIRED_FIELD_MESSAGE = '\u0417\u0430\u043F\u043E\u043B\u043D\u0438\u0442\u0435\u0020\u044D\u0442\u043E\u0020\u043F\u043E\u043B\u0435';
    </script>
    <script>if (window !== window.top) window.top.location = window.location;</script>
                <!-- Google Tag Manager -->
        <script>(function(w,d,s,l,i){w[l]=w[l]||[];w[l].push({'gtm.start':new Date().getTime(),event:'gtm.js'});var f=d.getElementsByTagName(s)[0],j=d.createElement(s),dl=l!='dataLayer'?'&l='+l:'';j.async=true;j.src='https://www.googletagmanager.com/gtm.js?id='+i+dl;f.parentNode.insertBefore(j,f);})(window,document,'script','dataLayer','GTM\u002DKPFKRQH');</script>
        <!-- End Google Tag Manager -->
        <title>
                        VAVADA Online Casino
            </title>
    <meta charset="UTF-8"/>
                <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes"/>
        <meta name="format-detection" content="telephone=no">
        <meta name="theme-color" content="#212132">
        <link rel="icon" type="image/vnd.microsoft.icon" href="https://static-c.vavada-cdn.net/favicon.ff6ef3a968017259399de45ecdbf0bb5.ico" />
                            <link rel="alternate" hreflang="en" href="/en/" />
                    <link rel="alternate" hreflang="az" href="/az/" />
                    <link rel="alternate" hreflang="bg" href="/bg/" />
                    <link rel="alternate" hreflang="de" href="/de/" />
                    <link rel="alternate" hreflang="el" href="/el/" />
                    <link rel="alternate" hreflang="es_MX" href="/es-mx/" />
                    <link rel="alternate" hreflang="fi" href="/fi/" />
                    <link rel="alternate" hreflang="fr_CA" href="/fr-ca/" />
                    <link rel="alternate" hreflang="hi" href="/hi/" />
                    <link rel="alternate" hreflang="hu" href="/hu/" />
                    <link rel="alternate" hreflang="it" href="/it/" />
                    <link rel="alternate" hreflang="ja" href="/ja/" />
                    <link rel="alternate" hreflang="kk" href="/kk/" />
                    <link rel="alternate" hreflang="ko" href="/ko/" />
                    <link rel="alternate" hreflang="pl" href="/pl/" />
                    <link rel="alternate" hreflang="pt_BR" href="/pt-br/" />
                    <link rel="alternate" hreflang="sv" href="/sv/" />
                    <link rel="alternate" hreflang="tr" href="/tr/" />
                    <link rel="alternate" hreflang="uk" href="/uk/" />
                    <link rel="alternate" hreflang="uz" href="/uz/" />
            
                <link rel="next" href="/ru/?order=hot&amp;page=2"/>
        <meta name="description" content="VAVADA Онлайн Казино: Слоты (Amatic, Amusnet, AvatarUX, Belatra Games, BGaming, BTG, Blueprint Gaming, Bullshark Games, EGT Digital, ELK, Endorphina, Hacksaw Gaming, InOut, Iron Dog Studio, Kalamba, NetEnt, Nolimit City, Novomatic, Penguin King, Peter &amp; Sons, PG Soft, Play’n Go, Playtech, Popiplay, Pragmatic Play, Print Studios, Push Gaming, Quickspin, Red Tiger, Relax, Shady Lady, Slotmill, SmartSoft, Sneaky Slots, TaDa Gaming, Three Oaks Gaming, Thunderkick, Top Spin, True Labs, Turbo Games, Yggdrasil), Рулетка, Блэкджек, Баккара, Покер"/>
</head>
<body style="">
            <!-- Google Tag Manager (noscript) -->
        <noscript><iframe src="https://www.googletagmanager.com/ns.html?id=GTM-KPFKRQH" height="0" width="0" style="display:none;visibility:hidden"></iframe></noscript>
        <!-- End Google Tag Manager (noscript) -->
            <div class="header_and_main " data-blur="blur">

                                
            <header class="beam" data-header>
                <div class="header_box beam_block">

                        
<a href="/ru/" class="snowplow_link main_logo ">
    <img src="https://static-c.vavada-cdn.net/img/vavada_logo.00d780d293083a5c59c784b2ff0aee16.svg" alt="Vavada logo">
</a>


                                            <div class="panel_non_authorized">
                                                            <div>
                                    <a href="/ru/login" class="snowplow_link link_enter">
                                        Войти
                                    </a>
                                    <button class="snowplow_link link_enter x_login-btn" data-pop_up_btn="login">
                                        Войти
                                    </button>
                                </div>

                                                                    <div>
                                        <a href="/ru/register/" class="snowplow_link  button_register btn_primary_small">
                                            <span>Зарегистрироваться</span>
                                        </a>
                                    </div>
                                
                                                                    <div class="header-login visibility_hidden" data-pop_up="login">
                                        <button class="header-login_btn-close" data-pop_up_btn="login">
                                            <svg width="20" height="20" viewBox="0 0 20 20" xmlns="http://www.w3.org/2000/svg">
    <path fill-rule="evenodd" clip-rule="evenodd" d="M10 1.714c-4.591 0-8.312 3.71-8.312 8.286 0 .953.161 1.868.457 2.718A8.313 8.313 0 0 0 10 18.285c2.294 0 4.37-.925 5.875-2.424a8.243 8.243 0 0 0 2.438-5.862A8.228 8.228 0 0 0 16.82 5.26 8.312 8.312 0 0 0 10 1.714ZM0 10C0 4.477 4.477 0 10 0a9.989 9.989 0 0 1 8.203 4.28A9.96 9.96 0 0 1 20 10a9.972 9.972 0 0 1-2.933 7.075A9.968 9.968 0 0 1 10 20a9.986 9.986 0 0 1-3.644-.685A10.024 10.024 0 0 1 .551 13.28 9.982 9.982 0 0 1 0 10Z"/>
    <path d="m11.238 10 2.632-2.631a.876.876 0 0 0-1.238-1.237L10 8.763 7.37 6.131a.876.876 0 0 0-1.237 1.237L8.763 10l-2.63 2.631a.877.877 0 0 0 0 1.238c.34.34.896.34 1.237 0L10 11.237l2.632 2.632a.877.877 0 0 0 1.238 0 .877.877 0 0 0 0-1.238L11.238 10Z"/>
</svg>

                                        </button>

                                                                                    
<form name="fos_user_login_form" method="post" action="/ru/login_check" class="snowplow_form login">

    
            <div class="box_form_input " ><label for="_username" class="required">Телефон или email</label><div class="box_input_text"><input type="text" id="_username" name="_username" required="required" placeholder="Телефон или email" /></div>
    </div>
    <div class="box_form_input"><label for="_password" class="required">Пароль</label><div class="box_input_text password" data-input_password="box">
            <div class="password_wrapper"><input type="password" id="_password" name="_password" required="required" class="private_field" placeholder="Пароль" /><div class="password_eye" data-input_password="eye">
                    <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 22.41 16.5">
  <defs>
    <style>
      .svg_eye .svg_color {
        fill: none;
        stroke: #646a87;
        stroke-linecap: round;
        stroke-linejoin: round;
        stroke-width: 1.5px;
      }
    </style>
  </defs>
  <g class="svg_eye">
    <path class="svg_color" d="M11.2,4.39C4.59,4.39.75,10.3.75,10.3s3.84,5.45,10.45,5.45S21.66,10.3,21.66,10.3,17.82,4.39,11.2,4.39Z"/>
    <path class="svg_color" d="M15.14,6.66a4.55,4.55,0,1,1-7.88,0"/>
    <path class="svg_color" d="M.75,5.75c2.31-2.46,6.13-5,10.45-5s8.14,2.54,10.45,5"/>
    <circle class="svg_color" cx="11.2" cy="8.93" r="1.36"/>
  </g>
</svg>

                </div>
            </div></div>
    </div>
    <div class="box_checkbox"><input type="checkbox" id="_remember_me" name="_remember_me" value="1" /><label for="_remember_me">Запомнить меня</label>
    </div>
    

    <div class="box_btn">
        <input type="submit" id="_submit" name="_submit" value="Войти" class="btn_primary" />
                    <div class="content forget_password">
                <a href="/ru/resetting/request">
                    Забыли пароль?
                </a>
            </div>
            </div>

<input type="hidden" id="_csrf_token" name="_csrf_token" value="8316df5a0dc9.60iU3nRh3ng6Y28e5W6dEAnN0DlZbGpOfc-SfTQPfbc.ghigvScW8zFsECgokSXNRkL45UgVLSJ6J4zBNU08SNCYEsyVQC2sKQ5TPg" /></form>

                                        
                                                                            </div>
                                                            
                            <button type="button" class="snowplow_button btn_help" data-help="btn_vivo_chat">
    <div class="img_box icon_question">
        <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 23.5 23.5">
  <defs>
    <style>
      .svg_question .svg_color {
        fill: none;
        stroke: #646a87;
        stroke-linecap: round;
        stroke-linejoin: round;
        stroke-width: 1.5px;
      }
    </style>
  </defs>
  <g class="svg_question">
    <path class="svg_color" d="M8.22,9.62a3.73,3.73,0,0,1,5.78-3A3.16,3.16,0,0,1,13.72,12c-.93.55-2,.82-2,1.44V15"/>
    <circle class="svg_color" cx="11.75" cy="11.75" r="11"/>
    <line class="svg_color" x1="11.79" y1="17.68" x2="11.79" y2="18.4"/>
  </g>
</svg>

    </div>
    <span>
        Помощь
    </span>
    <div class="btn_help_loader" aria-hidden="true">
        <div class="btn_help_loader_icon"></div>
    </div>
</button>

                        </div>
                                    </div>
            </header>
        
        <div class="main ">

            
                
                                                        <div class="carousel_outer_wrapper">
    <div class="carousel_inner_wrapper">
        <div class="keen-slider carousel carousel_init" id="carousel_main">
                                <div class="keen-slider__slide banner_jackpot">
        <div class="carousel_img">
            <picture class="banner_wrapper">
                <source type="image/webp" media="(min-width: 669px)" srcset="https://static-c.vavada-cdn.net/img/main_banner_slides/jackpot.desktop.60fb93713934ad61dbb5eb1643734376.webp, https://static-c.vavada-cdn.net/img/main_banner_slides/jackpot.desktop.x2.b91acfc9186c5cabf25827bf64684073.webp 2x">
                <source media="(min-width: 669px)" srcset="https://static-c.vavada-cdn.net/img/main_banner_slides/jackpot.desktop.1ae250c1ba941852232a15f87b7a4c97.jpg, https://static-c.vavada-cdn.net/img/main_banner_slides/jackpot.desktop.x2.73d3d7692602173e53246fe6e2e073e4.jpg 2x">

                <source type="image/webp" srcset="https://static-c.vavada-cdn.net/img/main_banner_slides/jackpot.mobile.ab4eb735baafe2dae63bdaacbe2af749.webp, https://static-c.vavada-cdn.net/img/main_banner_slides/jackpot.mobile.x2.6392105e0f32984a90b8841563e2e45f.webp 2x">
                <source srcset="https://static-c.vavada-cdn.net/img/main_banner_slides/jackpot.mobile.1aff9bb1a66dabdf0c274f5e3cb885bd.jpg, https://static-c.vavada-cdn.net/img/main_banner_slides/jackpot.mobile.x2.78ef46aeef40a5f9a872c83e699b89c5.jpg 2x">

                <img class="banner" src="https://static-c.vavada-cdn.net/img/main_banner_slides/jackpot.desktop.1ae250c1ba941852232a15f87b7a4c97.jpg">
            </picture>
            <div class="banner_jackpot_money_cards">
                <div class="banner_jackpot_money_card money_card_major">
                    <span class="money_card_amount money_card_amount_major"><span
    data-jackpot-amount="45319"
    data-jackpot-delay="2152"
    data-jackpot-currency="USD"
    data-jackpot-locale="ru"
>
    453,19 $
</span>
</span>
                </div>
                <div class="banner_jackpot_money_card money_card_mega">
                    <span class="money_card_amount money_card_amount_mega"><span
    data-jackpot-amount="20573692"
    data-jackpot-delay="807"
    data-jackpot-currency="USD"
    data-jackpot-locale="ru"
>
    205 736,92 $
</span>
</span>
                </div>
                <div class="banner_jackpot_money_card money_card_minor">
                    <span class="money_card_amount money_card_amount_minor"><span
    data-jackpot-amount="5409"
    data-jackpot-delay="1507"
    data-jackpot-currency="USD"
    data-jackpot-locale="ru"
>
    54,09 $
</span>
</span>
                </div>
            </div>
            <div class="carousel_jackpot-wrapper">
                <div class="carousel_jackpot-text">
                    Джекпоты VAVADA
                </div>
            </div>
        </div>
    </div>

                            <div class="keen-slider__slide banner_sport">
    <div class="carousel_img">
        <picture class="banner_wrapper">
            <source type="image/webp" media="(min-width: 669px)" srcset="https://static-c.vavada-cdn.net/img/main_banner_slides/sport.desktop.ee14c21424551f989f2bd3d5b575c9bc.webp, https://static-c.vavada-cdn.net/img/main_banner_slides/sport.desktop.x2.84a550fc78eebb957cffa018124d73a0.webp 2x">
            <source media="(min-width: 669px)" srcset="https://static-c.vavada-cdn.net/img/main_banner_slides/sport.desktop.fa131c0a5c80c874b2583093818c2aee.jpg, https://static-c.vavada-cdn.net/img/main_banner_slides/sport.desktop.x2.2082a64371d0467c69b97dfde1fe7a8c.jpg 2x">

            <source type="image/webp" srcset="https://static-c.vavada-cdn.net/img/main_banner_slides/sport.mobile.6e039b8e01638cdd88d957db510ae52b.webp, https://static-c.vavada-cdn.net/img/main_banner_slides/sport.mobile.x2.2adf91793b91620e29d02099721b653f.webp 2x">
            <source srcset="https://static-c.vavada-cdn.net/img/main_banner_slides/sport.mobile.3cf8bc2faac091843cc1efa534145a87.jpg, https://static-c.vavada-cdn.net/img/main_banner_slides/sport.mobile.x2.59f683399f9f50faa8c23bcd9a58aa85.jpg 2x">

            <img class="banner" src="https://static-c.vavada-cdn.net/img/main_banner_slides/sport.desktop.fa131c0a5c80c874b2583093818c2aee.jpg">
        </picture>
        <div class="carousel_sport-wrapper">
            <div class="carousel_sport-text">
                Бонус на экспресс до 100%
            </div>
        </div>
    </div>
</div>

                            <div class="keen-slider__slide banner_crypto-new">
    <div class="carousel_img">
        <picture class="banner_wrapper">
            <source type="image/webp" media="(min-width: 669px)" srcset="https://static-c.vavada-cdn.net/img/main_banner_slides/crypto_new.desktop.1b9409ac55a099bf9d562d5155ecbb34.webp, https://static-c.vavada-cdn.net/img/main_banner_slides/crypto_new.desktop.x2.c6a61123a1d02678c978ecd1043f7651.webp 2x">
            <source media="(min-width: 669px)" srcset="https://static-c.vavada-cdn.net/img/main_banner_slides/crypto_new.desktop.19a6d576d25b271025113833419b5527.jpg, https://static-c.vavada-cdn.net/img/main_banner_slides/crypto_new.desktop.x2.dff53767e420d54a16b54fe98211aea0.jpg 2x">

            <source type="image/webp" srcset="https://static-c.vavada-cdn.net/img/main_banner_slides/crypto_new.mobile.3bcd41ab439635fe58916769e7ca1ef3.webp, https://static-c.vavada-cdn.net/img/main_banner_slides/crypto_new.mobile.x2.4cbb489a1f0cc64df7dc612f74a057b1.webp 2x">
            <source srcset="https://static-c.vavada-cdn.net/img/main_banner_slides/crypto_new.mobile.e3a132e87ec0e776c53fc2cc8f502ab7.jpg, https://static-c.vavada-cdn.net/img/main_banner_slides/crypto_new.mobile.x2.9e7c37664afb54732e06ac6f705c7f6b.jpg 2x">

            <img class="banner" src="https://static-c.vavada-cdn.net/img/main_banner_slides/crypto_new.desktop.19a6d576d25b271025113833419b5527.jpg">
        </picture>
        <div class="carousel_crypto-new-wrapper">
            <div class="carousel_crypto-new-text">
                Криптотурнир X на реальные деньги
            </div>
        </div>
    </div>
</div>

                            <div class="keen-slider__slide banner_maxbet">
    <div class="carousel_img">
        <picture class="banner_wrapper">
            <source type="image/webp" media="(min-width: 669px)" srcset="https://static-c.vavada-cdn.net/img/main_banner_slides/maxbet.desktop.1a9e4a1cfaa3ef2f5de32e83b058a552.webp, https://static-c.vavada-cdn.net/img/main_banner_slides/maxbet.desktop.x2.cd6ff91536725fead30e7584b56f0517.webp 2x">
            <source media="(min-width: 669px)" srcset="https://static-c.vavada-cdn.net/img/main_banner_slides/maxbet.desktop.9ec97efd93732a13bab286815c49bc85.jpg, https://static-c.vavada-cdn.net/img/main_banner_slides/maxbet.desktop.x2.d8f79383624ec1e9f8aa8ee42b351405.jpg 2x">

            <source type="image/webp" srcset="https://static-c.vavada-cdn.net/img/main_banner_slides/maxbet.mobile.8f0b4a9133185e4bd05b07b81dc053bf.webp, https://static-c.vavada-cdn.net/img/main_banner_slides/maxbet.mobile.x2.660ca9ab2225d5010265eb85fb0c59b4.webp 2x">
            <source srcset="https://static-c.vavada-cdn.net/img/main_banner_slides/maxbet.mobile.4f629ee59b6c09ae98ef3d417aad141d.jpg, https://static-c.vavada-cdn.net/img/main_banner_slides/maxbet.mobile.x2.036cd3fc57742b61d4efa76b83c97f7e.jpg 2x">

            <img class="banner" src="https://static-c.vavada-cdn.net/img/main_banner_slides/maxbet.desktop.9ec97efd93732a13bab286815c49bc85.jpg">
        </picture>
        <div class="carousel_maxbet-wrapper">
            <div class="carousel_maxbet-text">
                                Эксклюзивные турниры только на VAVADA
            </div>
        </div>
    </div>
</div>

                            <div class="keen-slider__slide banner_megawin">
    <div class="carousel_img">
        <picture class="banner_wrapper">
            <source type="image/webp" media="(min-width: 669px)" srcset="https://static-c.vavada-cdn.net/img/main_banner_slides/megawin.desktop.2c8f2c60392cd4674224d74ee2f08bf7.webp, https://static-c.vavada-cdn.net/img/main_banner_slides/megawin.desktop.x2.18e5536db26c075ddc11cbeb2b41d053.webp 2x">
            <source media="(min-width: 669px)" srcset="https://static-c.vavada-cdn.net/img/main_banner_slides/megawin.desktop.87fed872350eb327f15e9a5fb6dbf8b0.jpg, https://static-c.vavada-cdn.net/img/main_banner_slides/megawin.desktop.x2.c8f56ead162e2f41e365bceb84feee3a.jpg 2x">

            <source type="image/webp" srcset="https://static-c.vavada-cdn.net/img/main_banner_slides/megawin.mobile.b74493c563bab79393b68f6c6c14d627.webp, https://static-c.vavada-cdn.net/img/main_banner_slides/megawin.mobile.x2.9f29df826fce53c746206cccf4b6db7a.webp 2x">
            <source srcset="https://static-c.vavada-cdn.net/img/main_banner_slides/megawin.mobile.a0d9573bed263d19b68137a740217822.jpg, https://static-c.vavada-cdn.net/img/main_banner_slides/megawin.mobile.x2.139d2cf7e8322d95517fb277b127747a.jpg 2x">

            <img class="banner" src="https://static-c.vavada-cdn.net/img/main_banner_slides/megawin.desktop.87fed872350eb327f15e9a5fb6dbf8b0.jpg">
        </picture>
        <div class="carousel_megawin-wrapper">
            <div class="carousel_megawin-text">
                Приветственный бонус до 1 000 $ + 100 фриспинов
            </div>
        </div>
    </div>
</div>

                    </div>
    </div>
</div>


                
                

                

                    <div class="beam-categories" data-navigation="beam">
    <nav class="nav-categories">
    <ul class="nav-categories_list">
                                    <li class="nav-categories_item x_slots"
                                            data-category="slots"
                >
                                                                                                            <a href="/ru/slots" class="nav-categories_link snowplow_link text_slots">
                        <div class="nav-categories_content">
                            <div class="nav-categories_img-wrapper">
                                <div class="nav-categories_img"></div>
                            </div>
                            <span class="nav-categories_text">
                                Слоты
                            </span>
                        </div>
                    </a>
                </li>
                                                <li class="nav-categories_item x_live"
                                            data-category="live"
                >
                                                                                                            <a href="/ru/live" class="nav-categories_link snowplow_link text_live">
                        <div class="nav-categories_content">
                            <div class="nav-categories_img-wrapper">
                                <div class="nav-categories_img"></div>
                            </div>
                            <span class="nav-categories_text">
                                Live-игры
                            </span>
                        </div>
                    </a>
                </li>
                                                <li class="nav-categories_item x_sports"
                                            data-category="sports"
                >
                                                                                    <a href="/ru/sports" class="nav-categories_link snowplow_link text_sports">
                        <div class="nav-categories_content">
                            <div class="nav-categories_img-wrapper">
                                <div class="nav-categories_img"></div>
                            </div>
                            <span class="nav-categories_text">
                                Спорт
                            </span>
                        </div>
                    </a>
                </li>
                                                <li class="nav-categories_item x_casino"
                                            data-category="casino"
                >
                                                                                                            <a href="/ru/casino" class="nav-categories_link snowplow_link text_casino">
                        <div class="nav-categories_content">
                            <div class="nav-categories_img-wrapper">
                                <div class="nav-categories_img"></div>
                            </div>
                            <span class="nav-categories_text">
                                Crash
                            </span>
                        </div>
                    </a>
                </li>
                                                <li class="nav-categories_item x_tournament"
                                            data-category="tournament"
                >
                                                                                                            <a href="/ru/tournaments/" class="nav-categories_link snowplow_link text_tournament">
                        <div class="nav-categories_content">
                            <div class="nav-categories_img-wrapper">
                                <div class="nav-categories_img"></div>
                            </div>
                            <span class="nav-categories_text">
                                Турниры
                            </span>
                        </div>
                    </a>
                </li>
                        </ul>
</nav>

    <canvas class="beam-categories_canvas" data-navigation="canvas"></canvas>
</div>


                    <div class="layer_games">
        <div class="block game-catalog" data-game="catalog">

            <div class="game-catalog_header">
            <div class="game-sort-and-filter">
            <button type="button" class="select game-filter snowplow_button" data-game-filter>
                <select data-select_redirect data-select_optgroup>
                                            <option value="/ru/?order=hot"
                                                                data-all-providers="all"                        >
                            Все провайдеры
                        </option>
                                            <option value="/ru/?filter%5B0%5D=amatic&amp;order=hot"
                                                                                        >
                            Amatic
                        </option>
                                            <option value="/ru/?filter%5B0%5D=amusnet&amp;order=hot"
                                                                                        >
                            Amusnet
                        </option>
                                            <option value="/ru/?filter%5B0%5D=avatar_ux&amp;order=hot"
                                                                                        >
                            AvatarUX
                        </option>
                                            <option value="/ru/?filter%5B0%5D=belatra&amp;order=hot"
                                                                                        >
                            Belatra Games
                        </option>
                                            <option value="/ru/?filter%5B0%5D=bgaming&amp;order=hot"
                                                                                        >
                            BGaming
                        </option>
                                            <option value="/ru/?filter%5B0%5D=big_time&amp;order=hot"
                                                                                        >
                            BTG
                        </option>
                                            <option value="/ru/?filter%5B0%5D=blueprint&amp;order=hot"
                                                                                        >
                            Blueprint Gaming
                        </option>
                                            <option value="/ru/?filter%5B0%5D=bullshark_games&amp;order=hot"
                                                                                        >
                            Bullshark Games
                        </option>
                                            <option value="/ru/?filter%5B0%5D=egt&amp;order=hot"
                                                                                        >
                            EGT Digital
                        </option>
                                            <option value="/ru/?filter%5B0%5D=elk&amp;order=hot"
                                                                                        >
                            ELK
                        </option>
                                            <option value="/ru/?filter%5B0%5D=endorphina&amp;order=hot"
                                                                                        >
                            Endorphina
                        </option>
                                            <option value="/ru/?filter%5B0%5D=evolution&amp;order=hot"
                                                                                        >
                            Evolution Gaming
                        </option>
                                            <option value="/ru/?filter%5B0%5D=ezugi&amp;order=hot"
                                                                                        >
                            Ezugi
                        </option>
                                            <option value="/ru/?filter%5B0%5D=hacksaw&amp;order=hot"
                                                                                        >
                            Hacksaw Gaming
                        </option>
                                            <option value="/ru/?filter%5B0%5D=in_out&amp;order=hot"
                                                                                        >
                            InOut
                        </option>
                                            <option value="/ru/?filter%5B0%5D=iron_dog&amp;order=hot"
                                                                                        >
                            Iron Dog Studio
                        </option>
                                            <option value="/ru/?filter%5B0%5D=kalamba&amp;order=hot"
                                                                                        >
                            Kalamba
                        </option>
                                            <option value="/ru/?filter%5B0%5D=netent&amp;order=hot"
                                                                                        >
                            NetEnt
                        </option>
                                            <option value="/ru/?filter%5B0%5D=nolimit_city&amp;order=hot"
                                                                                        >
                            Nolimit City
                        </option>
                                            <option value="/ru/?filter%5B0%5D=novomatic&amp;order=hot"
                                                                                        >
                            Novomatic
                        </option>
                                            <option value="/ru/?filter%5B0%5D=penguin_king&amp;order=hot"
                                                                                        >
                            Penguin King
                        </option>
                                            <option value="/ru/?filter%5B0%5D=peter_and_sons&amp;order=hot"
                                                                                        >
                            Peter &amp; Sons
                        </option>
                                            <option value="/ru/?filter%5B0%5D=pgsoft&amp;order=hot"
                                                                                        >
                            PG Soft
                        </option>
                                            <option value="/ru/?filter%5B0%5D=play_n_go&amp;order=hot"
                                                                                        >
                            Play’n Go
                        </option>
                                            <option value="/ru/?filter%5B0%5D=playtech&amp;order=hot"
                                                                                        >
                            Playtech
                        </option>
                                            <option value="/ru/?filter%5B0%5D=popiplay&amp;order=hot"
                                                                                        >
                            Popiplay
                        </option>
                                            <option value="/ru/?filter%5B0%5D=pragmatic_play&amp;order=hot"
                                                                                        >
                            Pragmatic Play
                        </option>
                                            <option value="/ru/?filter%5B0%5D=print_studios&amp;order=hot"
                                                                                        >
                            Print Studios
                        </option>
                                            <option value="/ru/?filter%5B0%5D=push&amp;order=hot"
                                                                                        >
                            Push Gaming
                        </option>
                                            <option value="/ru/?filter%5B0%5D=quickspin&amp;order=hot"
                                                                                        >
                            Quickspin
                        </option>
                                            <option value="/ru/?filter%5B0%5D=red_tiger&amp;order=hot"
                                                                                        >
                            Red Tiger
                        </option>
                                            <option value="/ru/?filter%5B0%5D=relax&amp;order=hot"
                                                                                        >
                            Relax
                        </option>
                                            <option value="/ru/?filter%5B0%5D=shady_lady&amp;order=hot"
                                                                                        >
                            Shady Lady
                        </option>
                                            <option value="/ru/?filter%5B0%5D=slotmill&amp;order=hot"
                                                                                        >
                            Slotmill
                        </option>
                                            <option value="/ru/?filter%5B0%5D=smartsoft&amp;order=hot"
                                                                                        >
                            SmartSoft
                        </option>
                                            <option value="/ru/?filter%5B0%5D=sneaky_slots&amp;order=hot"
                                                                                        >
                            Sneaky Slots
                        </option>
                                            <option value="/ru/?filter%5B0%5D=spribe&amp;order=hot"
                                                                                        >
                            Spribe
                        </option>
                                            <option value="/ru/?filter%5B0%5D=tadagaming&amp;order=hot"
                                                                                        >
                            TaDa Gaming
                        </option>
                                            <option value="/ru/?filter%5B0%5D=three_oaks&amp;order=hot"
                                                                                        >
                            Three Oaks Gaming
                        </option>
                                            <option value="/ru/?filter%5B0%5D=thunderkick&amp;order=hot"
                                                                                        >
                            Thunderkick
                        </option>
                                            <option value="/ru/?filter%5B0%5D=top_spin&amp;order=hot"
                                                                                        >
                            Top Spin
                        </option>
                                            <option value="/ru/?filter%5B0%5D=true_labs&amp;order=hot"
                                                                                        >
                            True Labs
                        </option>
                                            <option value="/ru/?filter%5B0%5D=turbo&amp;order=hot"
                                                                                        >
                            Turbo Games
                        </option>
                                            <option value="/ru/?filter%5B0%5D=yggdrasil&amp;order=hot"
                                                                                        >
                            Yggdrasil
                        </option>
                                    </select>
            </button>

            <ul class="game_sort">
                <li class="sort_hit">
                    <a href="/ru/?order=hot" class="sort_link snowplow_link">
                        <div class="game_sort_flag_hit active">
                            <svg viewBox="0 0 50 55" preserveAspectRatio="xMidYMin meet" fill="none" xmlns="http://www.w3.org/2000/svg">
    <g class="svg_flag_hit">
        <path class="svg_color" d="M0 55L25 43L50 55C50 36.6667 50 18.3333 50 0H0C0 18.3333 0 36.6667 0 55Z"/>
        <path d="M21.8241 13.3455C21.8241 12.9273 21.8241 12.6182 21.6318 12.3818C21.4396 12.1273 21.0743 12 20.5167 12C19.8823 12 19.5939 12.1636 19.4209 12.3818C19.2286 12.6182 19.2286 12.9273 19.2286 13.3455V16.5818H13.5955V13.3455C13.5955 12.9273 13.5955 12.6182 13.4032 12.3818C13.211 12.1273 12.8649 12 12.3073 12C11.7306 12 11.3845 12.1273 11.1923 12.3818C11 12.6182 11 12.9273 11 13.3455V22.6364C11 23.0727 11 23.3818 11.1923 23.6182C11.3845 23.8727 11.7306 24 12.3073 24C12.8649 24 13.211 23.8727 13.4032 23.6182C13.5955 23.3818 13.5955 23.0727 13.5955 22.6364V18.7455H19.2286V22.6364C19.2286 23.0727 19.2286 23.3818 19.4209 23.6182C19.5939 23.8364 19.8823 24 20.5167 24C21.0743 24 21.4396 23.8727 21.6318 23.6182C21.8241 23.3818 21.8241 23.0727 21.8241 22.6364V13.3455Z"
              fill="white"/>
        <path d="M27.1894 13.3455C27.1894 12.9455 27.1894 12.6182 26.9971 12.3818C26.8049 12.1273 26.4588 12 25.9013 12C25.3245 12 24.9784 12.1273 24.7862 12.3818C24.5939 12.6182 24.5939 12.9455 24.5939 13.3455V22.6364C24.5939 23.0727 24.5939 23.3818 24.7862 23.6182C24.9784 23.8727 25.3245 24 25.9013 24C26.4588 24 26.8049 23.8727 26.9971 23.6182C27.1894 23.3818 27.1894 23.0727 27.1894 22.6364V13.3455Z"
              fill="white"/>
        <path d="M35.1164 14.3273H37.6542C38.0579 14.3273 38.3655 14.3273 38.6155 14.1455C38.8654 13.9818 39 13.7091 39 13.2182C39 12.7455 38.8654 12.4909 38.6155 12.3273C38.3655 12.1455 38.0579 12.1273 37.6542 12.1273H30.0024C29.5794 12.1273 29.2718 12.1455 29.0219 12.3273C28.7719 12.4909 28.6373 12.7455 28.6373 13.2182C28.6373 13.7091 28.7719 13.9818 29.0219 14.1455C29.2718 14.3273 29.5794 14.3273 30.0024 14.3273H32.5209V22.6364C32.5209 23.0727 32.5209 23.3818 32.7132 23.6182C32.9054 23.8727 33.29 24 33.8283 24C34.3474 24 34.7319 23.8727 34.9241 23.6182C35.1164 23.3818 35.1164 23.0727 35.1164 22.6364V14.3273Z"
              fill="white"/>
    </g>
    <defs>
        <style>
            .svg_flag_hit .svg_color {
            fill: #A91FFF
            }
        </style>
    </defs>
</svg>

                        </div>
                    </a>
                </li>
                <li class="sort_new">
                    <a href="/ru/?order=new" class="sort_link snowplow_link">
                        <div class="game_sort_flag_new ">
                            <svg viewBox="0 0 50 55" preserveAspectRatio="xMidYMin meet" fill="none" xmlns="http://www.w3.org/2000/svg">
    <g class="svg_flag_new">
        <path class="svg_color" d="M0 55L25 43L50 55V0H0V55Z"/>
        <path d="M9.27844 16.0967L14.6065 22.9849C15.1147 23.6375 15.4653 24 16.1663 24C16.8499 24 17.2354 23.6556 17.2354 23.0211V13.3414C17.2354 12.9245 17.2354 12.6163 17.0602 12.3807C16.8849 12.145 16.587 12 16.0962 12C15.6055 12 15.3075 12.145 15.1323 12.3807C14.957 12.6163 14.957 12.9245 14.957 13.3414V19.7764L9.83928 13.0514C9.36607 12.4169 9.01554 12 8.17427 12C7.38558 12 7 12.3444 7 12.9607V22.6042C7 23.0393 7 23.3474 7.17526 23.5831C7.35053 23.8187 7.64848 23.9637 8.13922 23.9637C8.62996 23.9637 8.92791 23.8187 9.10317 23.5831C9.27844 23.3474 9.27844 23.0211 9.27844 22.6042V16.0967Z"
              fill="white"/>
        <path d="M22.2231 14.2477H25.0448C25.4129 14.2477 25.6933 14.2477 25.9212 14.0846C26.149 13.9215 26.2717 13.6495 26.2717 13.1964C26.2717 12.7251 26.149 12.4713 25.9212 12.3082C25.6933 12.145 25.4129 12.1269 25.0448 12.1269H21.0488C20.2426 12.1269 19.9271 12.435 19.9271 13.287V22.6949C19.9271 23.5287 20.2075 23.855 21.0488 23.855H25.4479C25.816 23.855 26.0964 23.855 26.3243 23.6918C26.5521 23.5287 26.6923 23.2568 26.6923 22.8036C26.6923 22.3323 26.5521 22.0786 26.3243 21.9154C26.0964 21.7523 25.816 21.7341 25.4479 21.7341H22.2231V18.7069H24.3788C24.7644 18.7069 25.0448 18.6888 25.2727 18.5257C25.5005 18.3625 25.6232 18.0906 25.6232 17.6375C25.6232 17.1843 25.5005 16.9305 25.2727 16.7674C25.0448 16.6042 24.7644 16.5861 24.3788 16.5861H22.2231V14.2477Z"
              fill="white"/>
        <path d="M35.2884 16.0967L37.3915 22.6042C37.6544 23.4199 37.9524 24 38.9689 24C39.9153 24 40.1432 23.4743 40.4061 22.4955L42.8773 13.432C42.9299 13.2326 43 12.997 43 12.7795C43 12.3082 42.667 12 41.8257 12C40.9144 12 40.7391 12.3444 40.5463 13.1601L38.8462 20.3927L36.7255 13.6314C36.4802 12.852 36.2874 12.435 35.376 12.435C34.4471 12.435 34.2718 12.8882 34.0265 13.6495L31.9058 20.3927L30.2232 13.1601C30.0304 12.3625 29.7851 12 28.8737 12C27.9974 12 27.6994 12.3444 27.6994 12.7976C27.6994 13.0151 27.7695 13.2689 27.8221 13.4864L30.1882 22.4955C30.4335 23.4562 30.6789 24 31.6429 24C32.6068 24 32.8872 23.4562 33.1677 22.6042L35.2884 16.0967Z"
              fill="white"/>
    </g>
    <defs>
        <style>
            .svg_flag_new .svg_color {
                fill: #4DD433
            }
        </style>
    </defs>
</svg>

                        </div>
                    </a>
                </li>
                            </ul>
        </div>
        <form class="form_search snowplow_form" action="/ru/" autocomplete="off">
            <div class="box_input_text search">
                <input type="search" name="search" placeholder="Поиск игр" value="" data-input-suggestion="/ru/games/suggestion" data-suggestion="game-search" />
                                <button class="search_submit"></button>
            </div>
        </form>
    </div>


                        <ul class="game-catalog_list" data-game="list">
                                        
    <li class="game-catalog_list-item">
        
<div class="gamecard  "
        data-ajax="favorite_gamecard" data-gamecard="show">
    <div class="gamecard_window">
        <ul class="gamecard_flags">
                                        <li class="game_flag game_flag_pre">
                    <img src="https://static-c.vavada-cdn.net/img/icons/icon_flags/icon_flag_pre.464c6a1c8c1f111a694a159fe9fbd297.svg"/>
                </li>
                                                            <li class="game_flag game_flag_favorite">
                <img src="https://static-c.vavada-cdn.net/img/icons/icon_flags/icon_flag_favorite.1dddb2ef0173b0b647089838e22c25b6.svg"/>
            </li>
        </ul>

        <div class="overlay">
            
            <div class="overlay_background "></div>
            
                        <div class="gamecard_links ">
                                    <a class="gamecard_play btn_approve_small snowplow_link" href="/ru/games/jade-legends/play">
                        <span>Играть</span>
                    </a>
                                                                    <div class="gamecard_bottom_links">
                                                    <a class="gamecard_demo snowplow_link" href="/ru/games/jade-legends/demo">
                                <span>Демо</span>
                            </a>
                                                                    </div>
                            </div>
            
        </div>

        <picture>
            <source srcset="https://img-c.vavada-cdn.net/_kq5x7U6OlGI4lM-E80U-9HK4Xqvs98xmn1pGrM3PZE/rs:fill/w:220/h:165/bG9jYWw6Ly8vOS85/Lzk5ZWIxYzM3Mzhm/MTE2MTIwYWQ0Y2Fh/NWQ2NmU5ZTQwNzk2/YTE1NzcucG5n.jpeg, https://img-c.vavada-cdn.net/yUw-W-WutDEHcK_ruhbN-AAyq--JnB-EfLL-I6m3-bk/rs:fill/w:440/h:330/bG9jYWw6Ly8vOS85/Lzk5ZWIxYzM3Mzhm/MTE2MTIwYWQ0Y2Fh/NWQ2NmU5ZTQwNzk2/YTE1NzcucG5n.jpeg 2x" media="(min-width: 1025px)">
            <source srcset="https://img-c.vavada-cdn.net/b-l9DSOgEZTbmI3nNJhed4LK5u3_Efu3_fLS-N3p3fU/rs:fill/w:232/h:174/bG9jYWw6Ly8vOS85/Lzk5ZWIxYzM3Mzhm/MTE2MTIwYWQ0Y2Fh/NWQ2NmU5ZTQwNzk2/YTE1NzcucG5n.jpeg, https://img-c.vavada-cdn.net/VjiWG9y-ZQV0Bw3tsylyTohWHktOOinjgCJ0Qh_1IxM/rs:fill/w:464/h:348/bG9jYWw6Ly8vOS85/Lzk5ZWIxYzM3Mzhm/MTE2MTIwYWQ0Y2Fh/NWQ2NmU5ZTQwNzk2/YTE1NzcucG5n.jpeg 2x" media="(min-width: 669px)">
            <source srcset="https://img-c.vavada-cdn.net/RP9VlGUJxkGxtDf0ocT-eBLguoB81M7o15rNLv43MkE/rs:fill/w:216/h:162/bG9jYWw6Ly8vOS85/Lzk5ZWIxYzM3Mzhm/MTE2MTIwYWQ0Y2Fh/NWQ2NmU5ZTQwNzk2/YTE1NzcucG5n.jpeg, https://img-c.vavada-cdn.net/3OYjP5Wo0lPjGf6623WFQbO8h5bnJ8aH1ucbF6JJBdQ/rs:fill/w:432/h:324/bG9jYWw6Ly8vOS85/Lzk5ZWIxYzM3Mzhm/MTE2MTIwYWQ0Y2Fh/NWQ2NmU5ZTQwNzk2/YTE1NzcucG5n.jpeg 2x">
            <img class="gamecard_img" src="https://img-c.vavada-cdn.net/b-l9DSOgEZTbmI3nNJhed4LK5u3_Efu3_fLS-N3p3fU/rs:fill/w:232/h:174/bG9jYWw6Ly8vOS85/Lzk5ZWIxYzM3Mzhm/MTE2MTIwYWQ0Y2Fh/NWQ2NmU5ZTQwNzk2/YTE1NzcucG5n.jpeg" loading="lazy"/>
        </picture>
    </div>

    <div class="gamecard_title">
        Jade Legends
    </div>
</div>

    </li>
                        
    <li class="game-catalog_list-item">
        
<div class="gamecard  "
        data-ajax="favorite_gamecard" data-gamecard="show">
    <div class="gamecard_window">
        <ul class="gamecard_flags">
                                        <li class="game_flag game_flag_pre">
                    <img src="https://static-c.vavada-cdn.net/img/icons/icon_flags/icon_flag_pre.464c6a1c8c1f111a694a159fe9fbd297.svg"/>
                </li>
                                                            <li class="game_flag game_flag_favorite">
                <img src="https://static-c.vavada-cdn.net/img/icons/icon_flags/icon_flag_favorite.1dddb2ef0173b0b647089838e22c25b6.svg"/>
            </li>
        </ul>

        <div class="overlay">
            
            <div class="overlay_background "></div>
            
                        <div class="gamecard_links ">
                                    <a class="gamecard_play btn_approve_small snowplow_link" href="/ru/games/money-plane/play">
                        <span>Играть</span>
                    </a>
                                                                    <div class="gamecard_bottom_links">
                                                    <a class="gamecard_demo snowplow_link" href="/ru/games/money-plane/demo">
                                <span>Демо</span>
                            </a>
                                                                    </div>
                            </div>
            
        </div>

        <picture>
            <source srcset="https://img-c.vavada-cdn.net/i5Q9wDkuzRHP2Vz-vXn8iU4XkOvs1LXUGVD74N5OPOs/rs:fill/w:220/h:165/bG9jYWw6Ly8vMi80/LzI0OGM1NzhkNTZj/MmMxZWYwZDJkYmI0/NjQzMTgyMDQ4YWRk/OTg2NWYucG5n.jpeg, https://img-c.vavada-cdn.net/GtG18ILudH0oFLbPiLANHUO7DxPn-3GqL_N1yqOkgnE/rs:fill/w:440/h:330/bG9jYWw6Ly8vMi80/LzI0OGM1NzhkNTZj/MmMxZWYwZDJkYmI0/NjQzMTgyMDQ4YWRk/OTg2NWYucG5n.jpeg 2x" media="(min-width: 1025px)">
            <source srcset="https://img-c.vavada-cdn.net/NHzQW9l0W9WDHTNwKeVJtafzV33ON46M8MJ6jvI_0h0/rs:fill/w:232/h:174/bG9jYWw6Ly8vMi80/LzI0OGM1NzhkNTZj/MmMxZWYwZDJkYmI0/NjQzMTgyMDQ4YWRk/OTg2NWYucG5n.jpeg, https://img-c.vavada-cdn.net/ef1ZK2oEMEqDuzHwnLjSd1thWvHE_Tzc_zvJlvOg-dM/rs:fill/w:464/h:348/bG9jYWw6Ly8vMi80/LzI0OGM1NzhkNTZj/MmMxZWYwZDJkYmI0/NjQzMTgyMDQ4YWRk/OTg2NWYucG5n.jpeg 2x" media="(min-width: 669px)">
            <source srcset="https://img-c.vavada-cdn.net/Mk8wXyjCf3hD8YvL0Ddq1M-lLJffx3Nh22MizXg5I5s/rs:fill/w:216/h:162/bG9jYWw6Ly8vMi80/LzI0OGM1NzhkNTZj/MmMxZWYwZDJkYmI0/NjQzMTgyMDQ4YWRk/OTg2NWYucG5n.jpeg, https://img-c.vavada-cdn.net/cqAPcwlx2pebBArNLrlSI2hx0o-yMZJjiwPdR7x3CYk/rs:fill/w:432/h:324/bG9jYWw6Ly8vMi80/LzI0OGM1NzhkNTZj/MmMxZWYwZDJkYmI0/NjQzMTgyMDQ4YWRk/OTg2NWYucG5n.jpeg 2x">
            <img class="gamecard_img" src="https://img-c.vavada-cdn.net/NHzQW9l0W9WDHTNwKeVJtafzV33ON46M8MJ6jvI_0h0/rs:fill/w:232/h:174/bG9jYWw6Ly8vMi80/LzI0OGM1NzhkNTZj/MmMxZWYwZDJkYmI0/NjQzMTgyMDQ4YWRk/OTg2NWYucG5n.jpeg" loading="lazy"/>
        </picture>
    </div>

    <div class="gamecard_title">
        Money Plane
    </div>
</div>

    </li>
                        
    <li class="game-catalog_list-item">
        
<div class="gamecard  "
        data-ajax="favorite_gamecard" data-gamecard="show">
    <div class="gamecard_window">
        <ul class="gamecard_flags">
                                                                <li class="game_flag game_flag_hit">
                    <img src="https://static-c.vavada-cdn.net/img/icons/icon_flags/icon_flag_hit.f2669313917c532f4c96c433ae1503ec.svg"/>
                </li>
                                        <li class="game_flag game_flag_new">
                    <img src="https://static-c.vavada-cdn.net/img/icons/icon_flags/icon_flag_new.e47179b530f9b61349500781be913181.svg"/>
                </li>
                        <li class="game_flag game_flag_favorite">
                <img src="https://static-c.vavada-cdn.net/img/icons/icon_flags/icon_flag_favorite.1dddb2ef0173b0b647089838e22c25b6.svg"/>
            </li>
        </ul>

        <div class="overlay">
            
            <div class="overlay_background "></div>
            
                        <div class="gamecard_links ">
                                    <a class="gamecard_play btn_approve_small snowplow_link" href="/ru/games/greedy-alice-2-bigger-bites/play">
                        <span>Играть</span>
                    </a>
                                                                    <div class="gamecard_bottom_links">
                                                    <a class="gamecard_demo snowplow_link" href="/ru/games/greedy-alice-2-bigger-bites/demo">
                                <span>Демо</span>
                            </a>
                                                                    </div>
                            </div>
            
        </div>

        <picture>
            <source srcset="https://img-c.vavada-cdn.net/iV-Udc1189KP2cbD9ZDWKImG2qWCmn3okSut3w1rmL4/rs:fill/w:220/h:165/bG9jYWw6Ly8vZC9l/L2RlZWI1YTYzZTEx/MjI4MTcyMzNlZDY0/NmUwZjdlZGE5NWIz/NzVjOTYucG5n.jpeg, https://img-c.vavada-cdn.net/4cmAZ-YOoV_ODZoZnTgAwhKRD-8J9uzvmSXZccaMe94/rs:fill/w:440/h:330/bG9jYWw6Ly8vZC9l/L2RlZWI1YTYzZTEx/MjI4MTcyMzNlZDY0/NmUwZjdlZGE5NWIz/NzVjOTYucG5n.jpeg 2x" media="(min-width: 1025px)">
            <source srcset="https://img-c.vavada-cdn.net/ubLDdQSJ0IkcZAMsgi5sYz-cJeFHWyyFNZE1TSeU8rQ/rs:fill/w:232/h:174/bG9jYWw6Ly8vZC9l/L2RlZWI1YTYzZTEx/MjI4MTcyMzNlZDY0/NmUwZjdlZGE5NWIz/NzVjOTYucG5n.jpeg, https://img-c.vavada-cdn.net/pMveke5leo-Iz3kDfN5KOudNCXJc_qxWpNEM_eR2xpU/rs:fill/w:464/h:348/bG9jYWw6Ly8vZC9l/L2RlZWI1YTYzZTEx/MjI4MTcyMzNlZDY0/NmUwZjdlZGE5NWIz/NzVjOTYucG5n.jpeg 2x" media="(min-width: 669px)">
            <source srcset="https://img-c.vavada-cdn.net/J8iXMlcizR3jr3QzAPIv-FbU87K2t8mb6R5Hu3X9GMU/rs:fill/w:216/h:162/bG9jYWw6Ly8vZC9l/L2RlZWI1YTYzZTEx/MjI4MTcyMzNlZDY0/NmUwZjdlZGE5NWIz/NzVjOTYucG5n.jpeg, https://img-c.vavada-cdn.net/rDIclgysB7_hVQsKRXYE7cOQp0QFMcpHLqU3czKxvV4/rs:fill/w:432/h:324/bG9jYWw6Ly8vZC9l/L2RlZWI1YTYzZTEx/MjI4MTcyMzNlZDY0/NmUwZjdlZGE5NWIz/NzVjOTYucG5n.jpeg 2x">
            <img class="gamecard_img" src="https://img-c.vavada-cdn.net/ubLDdQSJ0IkcZAMsgi5sYz-cJeFHWyyFNZE1TSeU8rQ/rs:fill/w:232/h:174/bG9jYWw6Ly8vZC9l/L2RlZWI1YTYzZTEx/MjI4MTcyMzNlZDY0/NmUwZjdlZGE5NWIz/NzVjOTYucG5n.jpeg" loading="lazy"/>
        </picture>
    </div>

    <div class="gamecard_title">
        Greedy Alice 2: Bigger Bites
    </div>
</div>

    </li>
                        
    <li class="game-catalog_list-item">
        
<div class="gamecard  "
        data-ajax="favorite_gamecard" data-gamecard="show">
    <div class="gamecard_window">
        <ul class="gamecard_flags">
                                                                <li class="game_flag game_flag_hit">
                    <img src="https://static-c.vavada-cdn.net/img/icons/icon_flags/icon_flag_hit.f2669313917c532f4c96c433ae1503ec.svg"/>
                </li>
                                        <li class="game_flag game_flag_new">
                    <img src="https://static-c.vavada-cdn.net/img/icons/icon_flags/icon_flag_new.e47179b530f9b61349500781be913181.svg"/>
                </li>
                        <li class="game_flag game_flag_favorite">
                <img src="https://static-c.vavada-cdn.net/img/icons/icon_flags/icon_flag_favorite.1dddb2ef0173b0b647089838e22c25b6.svg"/>
            </li>
        </ul>

        <div class="overlay">
            
            <div class="overlay_background "></div>
            
                        <div class="gamecard_links ">
                                    <a class="gamecard_play btn_approve_small snowplow_link" href="/ru/games/the-dog-house-megaways-1000/play">
                        <span>Играть</span>
                    </a>
                                                                    <div class="gamecard_bottom_links">
                                                    <a class="gamecard_demo snowplow_link" href="/ru/games/the-dog-house-megaways-1000/demo">
                                <span>Демо</span>
                            </a>
                                                                    </div>
                            </div>
            
        </div>

        <picture>
            <source srcset="https://img-c.vavada-cdn.net/h2WbLInHBL30lrDWRt3sd9bVa2uMCmPR-s67W795PKA/rs:fill/w:220/h:165/bG9jYWw6Ly8vZC83/L2Q3Y2RlMzc0ZmZk/NGIxMzU0NTZlMWM4/NTRmZDk5MzNlMjVk/MjBjZGMucG5n.jpeg, https://img-c.vavada-cdn.net/o08Q1syJ5M9GLqnMTojktp2tX0ktaibz2X8EJOoSWuo/rs:fill/w:440/h:330/bG9jYWw6Ly8vZC83/L2Q3Y2RlMzc0ZmZk/NGIxMzU0NTZlMWM4/NTRmZDk5MzNlMjVk/MjBjZGMucG5n.jpeg 2x" media="(min-width: 1025px)">
            <source srcset="https://img-c.vavada-cdn.net/Qv6uMswUFxVjpLViGRWw-6jIaIi8o_sEdc59BSR2khk/rs:fill/w:232/h:174/bG9jYWw6Ly8vZC83/L2Q3Y2RlMzc0ZmZk/NGIxMzU0NTZlMWM4/NTRmZDk5MzNlMjVk/MjBjZGMucG5n.jpeg, https://img-c.vavada-cdn.net/IQC-HRuRCSKdk9vWjsFGrZ9zGnBFmBDBdwcRaJTkoyk/rs:fill/w:464/h:348/bG9jYWw6Ly8vZC83/L2Q3Y2RlMzc0ZmZk/NGIxMzU0NTZlMWM4/NTRmZDk5MzNlMjVk/MjBjZGMucG5n.jpeg 2x" media="(min-width: 669px)">
            <source srcset="https://img-c.vavada-cdn.net/jDtcMBJgJqDQcdPc-KVI_E32Heu1yJuF9sqNlENICYk/rs:fill/w:216/h:162/bG9jYWw6Ly8vZC83/L2Q3Y2RlMzc0ZmZk/NGIxMzU0NTZlMWM4/NTRmZDk5MzNlMjVk/MjBjZGMucG5n.jpeg, https://img-c.vavada-cdn.net/gMZoHDMLjVScsVSyTKlc0OFv2Iz-zQdrSSdnqQBjBh8/rs:fill/w:432/h:324/bG9jYWw6Ly8vZC83/L2Q3Y2RlMzc0ZmZk/NGIxMzU0NTZlMWM4/NTRmZDk5MzNlMjVk/MjBjZGMucG5n.jpeg 2x">
            <img class="gamecard_img" src="https://img-c.vavada-cdn.net/Qv6uMswUFxVjpLViGRWw-6jIaIi8o_sEdc59BSR2khk/rs:fill/w:232/h:174/bG9jYWw6Ly8vZC83/L2Q3Y2RlMzc0ZmZk/NGIxMzU0NTZlMWM4/NTRmZDk5MzNlMjVk/MjBjZGMucG5n.jpeg" loading="lazy"/>
        </picture>
    </div>

    <div class="gamecard_title">
        The Dog House Megaways 1000
    </div>
</div>

    </li>
                        
    <li class="game-catalog_list-item">
        
<div class="gamecard  "
        data-ajax="favorite_gamecard" data-gamecard="show">
    <div class="gamecard_window">
        <ul class="gamecard_flags">
                                                                        <li class="game_flag game_flag_favorite">
                <img src="https://static-c.vavada-cdn.net/img/icons/icon_flags/icon_flag_favorite.1dddb2ef0173b0b647089838e22c25b6.svg"/>
            </li>
        </ul>

        <div class="overlay">
            
            <div class="overlay_background "></div>
            
                        <div class="gamecard_links ">
                                    <a class="gamecard_play btn_approve_small snowplow_link" href="/ru/games/wild-bounty-showdown/play">
                        <span>Играть</span>
                    </a>
                                                            </div>
            
        </div>

        <picture>
            <source srcset="https://img-c.vavada-cdn.net/DW1YRkSYdHmv1lCUdi75_1mTKKJhflHM-iQ0KM3DBWI/rs:fill/w:220/h:165/bG9jYWw6Ly8vYy84/L2M4OTZkNjA3ZTI4/YzI4ZTlhMWU3MTM5/OTc5ZDU0ZGFkYmE2/ZWNmNDAucG5n.jpeg, https://img-c.vavada-cdn.net/jmbsne5o8wfV4IDNwGXTySNHs6moCS71gKDq8hmqm-c/rs:fill/w:440/h:330/bG9jYWw6Ly8vYy84/L2M4OTZkNjA3ZTI4/YzI4ZTlhMWU3MTM5/OTc5ZDU0ZGFkYmE2/ZWNmNDAucG5n.jpeg 2x" media="(min-width: 1025px)">
            <source srcset="https://img-c.vavada-cdn.net/AzljPJYfzli40-TZ5qd_-byHvKftWydLwnIlQBd6o3o/rs:fill/w:232/h:174/bG9jYWw6Ly8vYy84/L2M4OTZkNjA3ZTI4/YzI4ZTlhMWU3MTM5/OTc5ZDU0ZGFkYmE2/ZWNmNDAucG5n.jpeg, https://img-c.vavada-cdn.net/rlw5qxiwMiRxTsNt-WqE_0GBoRgWtRtK8nsoURGTzWo/rs:fill/w:464/h:348/bG9jYWw6Ly8vYy84/L2M4OTZkNjA3ZTI4/YzI4ZTlhMWU3MTM5/OTc5ZDU0ZGFkYmE2/ZWNmNDAucG5n.jpeg 2x" media="(min-width: 669px)">
            <source srcset="https://img-c.vavada-cdn.net/YEmevWbUnj5UEe5p3D9wCyt4vHfWf4EvlCdOJZhN9SE/rs:fill/w:216/h:162/bG9jYWw6Ly8vYy84/L2M4OTZkNjA3ZTI4/YzI4ZTlhMWU3MTM5/OTc5ZDU0ZGFkYmE2/ZWNmNDAucG5n.jpeg, https://img-c.vavada-cdn.net/f7SqRTC2-_xg4F294i105iDygdz-YWslFmTjiFQN6LI/rs:fill/w:432/h:324/bG9jYWw6Ly8vYy84/L2M4OTZkNjA3ZTI4/YzI4ZTlhMWU3MTM5/OTc5ZDU0ZGFkYmE2/ZWNmNDAucG5n.jpeg 2x">
            <img class="gamecard_img" src="https://img-c.vavada-cdn.net/AzljPJYfzli40-TZ5qd_-byHvKftWydLwnIlQBd6o3o/rs:fill/w:232/h:174/bG9jYWw6Ly8vYy84/L2M4OTZkNjA3ZTI4/YzI4ZTlhMWU3MTM5/OTc5ZDU0ZGFkYmE2/ZWNmNDAucG5n.jpeg" loading="lazy"/>
        </picture>
    </div>

    <div class="gamecard_title">
        Wild Bounty Showdown
    </div>
</div>

    </li>
                        
    <li class="game-catalog_list-item">
        
<div class="gamecard  "
        data-ajax="favorite_gamecard" data-gamecard="show">
    <div class="gamecard_window">
        <ul class="gamecard_flags">
                                                                        <li class="game_flag game_flag_favorite">
                <img src="https://static-c.vavada-cdn.net/img/icons/icon_flags/icon_flag_favorite.1dddb2ef0173b0b647089838e22c25b6.svg"/>
            </li>
        </ul>

        <div class="overlay">
            
            <div class="overlay_background "></div>
            
                        <div class="gamecard_links ">
                                    <a class="gamecard_play btn_approve_small snowplow_link" href="/ru/games/Gates%20of%20Olympus%20Super%20Scatter/play">
                        <span>Играть</span>
                    </a>
                                                                    <div class="gamecard_bottom_links">
                                                    <a class="gamecard_demo snowplow_link" href="/ru/games/Gates%20of%20Olympus%20Super%20Scatter/demo">
                                <span>Демо</span>
                            </a>
                                                                    </div>
                            </div>
            
        </div>

        <picture>
            <source srcset="https://img-c.vavada-cdn.net/DO4v8KhGhCPsr-DdM84_xCt67UQJNcO7EQNX1oDd7u8/rs:fill/w:220/h:165/bG9jYWw6Ly8vMC8z/LzAzNWI1OWQ0NTQ2/NGEyMWUwM2MzOGU4/YTg2Zjk0ZDBkYTRj/N2E4MzAuanBn.jpeg, https://img-c.vavada-cdn.net/baP1I3cxV6vuopf_5Hs7BB2PgnNdQ_ae3AaeqvlvgEI/rs:fill/w:440/h:330/bG9jYWw6Ly8vMC8z/LzAzNWI1OWQ0NTQ2/NGEyMWUwM2MzOGU4/YTg2Zjk0ZDBkYTRj/N2E4MzAuanBn.jpeg 2x" media="(min-width: 1025px)">
            <source srcset="https://img-c.vavada-cdn.net/-V-GNNFoSyvvntiRc3ZvKkH3rUOdp5ztIseqjcjQZCM/rs:fill/w:232/h:174/bG9jYWw6Ly8vMC8z/LzAzNWI1OWQ0NTQ2/NGEyMWUwM2MzOGU4/YTg2Zjk0ZDBkYTRj/N2E4MzAuanBn.jpeg, https://img-c.vavada-cdn.net/Gcret6OThtruUIC1iqHYfKDRg72NlCtLPOpf9INsBOE/rs:fill/w:464/h:348/bG9jYWw6Ly8vMC8z/LzAzNWI1OWQ0NTQ2/NGEyMWUwM2MzOGU4/YTg2Zjk0ZDBkYTRj/N2E4MzAuanBn.jpeg 2x" media="(min-width: 669px)">
            <source srcset="https://img-c.vavada-cdn.net/ELYgCAgAWgJXlSoPP9He1jDU0YBwFGpd1GqUdJ7lScA/rs:fill/w:216/h:162/bG9jYWw6Ly8vMC8z/LzAzNWI1OWQ0NTQ2/NGEyMWUwM2MzOGU4/YTg2Zjk0ZDBkYTRj/N2E4MzAuanBn.jpeg, https://img-c.vavada-cdn.net/x9R2BrlzWqtdqgvgwoCC5ekzESIwn_G7CCwSS-wiuQI/rs:fill/w:432/h:324/bG9jYWw6Ly8vMC8z/LzAzNWI1OWQ0NTQ2/NGEyMWUwM2MzOGU4/YTg2Zjk0ZDBkYTRj/N2E4MzAuanBn.jpeg 2x">
            <img class="gamecard_img" src="https://img-c.vavada-cdn.net/-V-GNNFoSyvvntiRc3ZvKkH3rUOdp5ztIseqjcjQZCM/rs:fill/w:232/h:174/bG9jYWw6Ly8vMC8z/LzAzNWI1OWQ0NTQ2/NGEyMWUwM2MzOGU4/YTg2Zjk0ZDBkYTRj/N2E4MzAuanBn.jpeg" loading="lazy"/>
        </picture>
    </div>

    <div class="gamecard_title">
        Gates of Olympus Super Scatter
    </div>
</div>

    </li>
                        
    <li class="game-catalog_list-item">
        
<div class="gamecard  "
        data-ajax="favorite_gamecard" data-gamecard="show">
    <div class="gamecard_window">
        <ul class="gamecard_flags">
                                                                        <li class="game_flag game_flag_favorite">
                <img src="https://static-c.vavada-cdn.net/img/icons/icon_flags/icon_flag_favorite.1dddb2ef0173b0b647089838e22c25b6.svg"/>
            </li>
        </ul>

        <div class="overlay">
            
            <div class="overlay_background "></div>
            
                        <div class="gamecard_links ">
                                    <a class="gamecard_play btn_approve_small snowplow_link" href="/ru/games/dog-house/play">
                        <span>Играть</span>
                    </a>
                                                                    <div class="gamecard_bottom_links">
                                                    <a class="gamecard_demo snowplow_link" href="/ru/games/dog-house/demo">
                                <span>Демо</span>
                            </a>
                                                                    </div>
                            </div>
            
        </div>

        <picture>
            <source srcset="https://img-c.vavada-cdn.net/P-JqmCy52OoIr-PQMyVkcG8soXEq7yIh4PiLYvYIeuU/rs:fill/w:220/h:165/bG9jYWw6Ly8vNy8z/LzczMmQzNDJmZTg4/MTA2YzNlMzJiNDVm/OTY4MGYyOGM2ZWMy/MmFkMzIucG5n.jpeg, https://img-c.vavada-cdn.net/79PANoWGFshxbnJvep6pSF9ki9gxr5Sk1MsmLcdc000/rs:fill/w:440/h:330/bG9jYWw6Ly8vNy8z/LzczMmQzNDJmZTg4/MTA2YzNlMzJiNDVm/OTY4MGYyOGM2ZWMy/MmFkMzIucG5n.jpeg 2x" media="(min-width: 1025px)">
            <source srcset="https://img-c.vavada-cdn.net/InaYqXVRq0DfA7JL79NAOu3iRw8RQwITyt3jGy2E_po/rs:fill/w:232/h:174/bG9jYWw6Ly8vNy8z/LzczMmQzNDJmZTg4/MTA2YzNlMzJiNDVm/OTY4MGYyOGM2ZWMy/MmFkMzIucG5n.jpeg, https://img-c.vavada-cdn.net/cHfaJdbP9ebn_JLIWxmeZgsW2NBIfoyDaZ_-cghy1vQ/rs:fill/w:464/h:348/bG9jYWw6Ly8vNy8z/LzczMmQzNDJmZTg4/MTA2YzNlMzJiNDVm/OTY4MGYyOGM2ZWMy/MmFkMzIucG5n.jpeg 2x" media="(min-width: 669px)">
            <source srcset="https://img-c.vavada-cdn.net/n6RkWMrg7xyV8-J08_ewmsXWgjb6qZ0cYizGZVUKL3c/rs:fill/w:216/h:162/bG9jYWw6Ly8vNy8z/LzczMmQzNDJmZTg4/MTA2YzNlMzJiNDVm/OTY4MGYyOGM2ZWMy/MmFkMzIucG5n.jpeg, https://img-c.vavada-cdn.net/hQHNj3LIkiy_067q1TFeQPLuyn_AT3YkfnKQsz0fN7w/rs:fill/w:432/h:324/bG9jYWw6Ly8vNy8z/LzczMmQzNDJmZTg4/MTA2YzNlMzJiNDVm/OTY4MGYyOGM2ZWMy/MmFkMzIucG5n.jpeg 2x">
            <img class="gamecard_img" src="https://img-c.vavada-cdn.net/InaYqXVRq0DfA7JL79NAOu3iRw8RQwITyt3jGy2E_po/rs:fill/w:232/h:174/bG9jYWw6Ly8vNy8z/LzczMmQzNDJmZTg4/MTA2YzNlMzJiNDVm/OTY4MGYyOGM2ZWMy/MmFkMzIucG5n.jpeg" loading="lazy"/>
        </picture>
    </div>

    <div class="gamecard_title">
        The Dog House
    </div>
</div>

    </li>
                        
    <li class="game-catalog_list-item">
        
<div class="gamecard  "
        data-ajax="favorite_gamecard" data-gamecard="show">
    <div class="gamecard_window">
        <ul class="gamecard_flags">
                                                                        <li class="game_flag game_flag_favorite">
                <img src="https://static-c.vavada-cdn.net/img/icons/icon_flags/icon_flag_favorite.1dddb2ef0173b0b647089838e22c25b6.svg"/>
            </li>
        </ul>

        <div class="overlay">
            
            <div class="overlay_background "></div>
            
                        <div class="gamecard_links ">
                                    <a class="gamecard_play btn_approve_small snowplow_link" href="/ru/games/gates-of-olympus-1000/play">
                        <span>Играть</span>
                    </a>
                                                                    <div class="gamecard_bottom_links">
                                                    <a class="gamecard_demo snowplow_link" href="/ru/games/gates-of-olympus-1000/demo">
                                <span>Демо</span>
                            </a>
                                                                    </div>
                            </div>
            
        </div>

        <picture>
            <source srcset="https://img-c.vavada-cdn.net/1_oEClHM5_rTcXd7RMG2wqhp2OGtAGeQchpY5kH4738/rs:fill/w:220/h:165/bG9jYWw6Ly8vZi85/L2Y5ZjVjYzFhNjAy/ZGIzMTc2ZWMzMDlk/M2U1NmZlNTcxOGI3/YTg4YTMucG5n.jpeg, https://img-c.vavada-cdn.net/uzk8Xz4u_LoCuJb0xFPleIvq08DLnoQ4ovEiD2Uys-8/rs:fill/w:440/h:330/bG9jYWw6Ly8vZi85/L2Y5ZjVjYzFhNjAy/ZGIzMTc2ZWMzMDlk/M2U1NmZlNTcxOGI3/YTg4YTMucG5n.jpeg 2x" media="(min-width: 1025px)">
            <source srcset="https://img-c.vavada-cdn.net/4Xs-nt4wtblzAHSbuUneipXnqJcrzATXBGjI3hKTHSg/rs:fill/w:232/h:174/bG9jYWw6Ly8vZi85/L2Y5ZjVjYzFhNjAy/ZGIzMTc2ZWMzMDlk/M2U1NmZlNTcxOGI3/YTg4YTMucG5n.jpeg, https://img-c.vavada-cdn.net/Ouk2-Dytu9z78_JsLOr37wemqBF5yuaEBe4Hke0jZPw/rs:fill/w:464/h:348/bG9jYWw6Ly8vZi85/L2Y5ZjVjYzFhNjAy/ZGIzMTc2ZWMzMDlk/M2U1NmZlNTcxOGI3/YTg4YTMucG5n.jpeg 2x" media="(min-width: 669px)">
            <source srcset="https://img-c.vavada-cdn.net/buFWYaEB7v4kxkycjaIk3ljFbrD9KMSxKfF92-5HFcs/rs:fill/w:216/h:162/bG9jYWw6Ly8vZi85/L2Y5ZjVjYzFhNjAy/ZGIzMTc2ZWMzMDlk/M2U1NmZlNTcxOGI3/YTg4YTMucG5n.jpeg, https://img-c.vavada-cdn.net/oanD1QInCB60zqMHzZgv2g0lyH5hAUHDf90ClXNdZxU/rs:fill/w:432/h:324/bG9jYWw6Ly8vZi85/L2Y5ZjVjYzFhNjAy/ZGIzMTc2ZWMzMDlk/M2U1NmZlNTcxOGI3/YTg4YTMucG5n.jpeg 2x">
            <img class="gamecard_img" src="https://img-c.vavada-cdn.net/4Xs-nt4wtblzAHSbuUneipXnqJcrzATXBGjI3hKTHSg/rs:fill/w:232/h:174/bG9jYWw6Ly8vZi85/L2Y5ZjVjYzFhNjAy/ZGIzMTc2ZWMzMDlk/M2U1NmZlNTcxOGI3/YTg4YTMucG5n.jpeg" loading="lazy"/>
        </picture>
    </div>

    <div class="gamecard_title">
        Gates of Olympus 1000
    </div>
</div>

    </li>
                        
    <li class="game-catalog_list-item">
        
<div class="gamecard  "
        data-ajax="favorite_gamecard" data-gamecard="show">
    <div class="gamecard_window">
        <ul class="gamecard_flags">
                                                                        <li class="game_flag game_flag_favorite">
                <img src="https://static-c.vavada-cdn.net/img/icons/icon_flags/icon_flag_favorite.1dddb2ef0173b0b647089838e22c25b6.svg"/>
            </li>
        </ul>

        <div class="overlay">
            
            <div class="overlay_background "></div>
            
                        <div class="gamecard_links ">
                                    <a class="gamecard_play btn_approve_small snowplow_link" href="/ru/games/duck-hunters/play">
                        <span>Играть</span>
                    </a>
                                                                    <div class="gamecard_bottom_links">
                                                    <a class="gamecard_demo snowplow_link" href="/ru/games/duck-hunters/demo">
                                <span>Демо</span>
                            </a>
                                                                    </div>
                            </div>
            
        </div>

        <picture>
            <source srcset="https://img-c.vavada-cdn.net/5kelC5k3pSghdXWVJXH34tviqDWFpfiGuQJuHX4APLI/rs:fill/w:220/h:165/bG9jYWw6Ly8vZi84/L2Y4Y2RhZDJlOTA3/YWIxOWIzODQ5NDc3/NDJjOGQ3ZGM5ZWQ4/YTlmNjIucG5n.jpeg, https://img-c.vavada-cdn.net/jHayfInrrM8D67DYsOq_yzQtoUvj76F17PBsxYu6VYs/rs:fill/w:440/h:330/bG9jYWw6Ly8vZi84/L2Y4Y2RhZDJlOTA3/YWIxOWIzODQ5NDc3/NDJjOGQ3ZGM5ZWQ4/YTlmNjIucG5n.jpeg 2x" media="(min-width: 1025px)">
            <source srcset="https://img-c.vavada-cdn.net/ODmfX61HvCEQHbA-mbYST8UvEm03k4SH0VUSJ5ThHRo/rs:fill/w:232/h:174/bG9jYWw6Ly8vZi84/L2Y4Y2RhZDJlOTA3/YWIxOWIzODQ5NDc3/NDJjOGQ3ZGM5ZWQ4/YTlmNjIucG5n.jpeg, https://img-c.vavada-cdn.net/qZ0_Q2xBAkJQqOJD5Vqi5VbI9EOg5bNtILi4LQV26sk/rs:fill/w:464/h:348/bG9jYWw6Ly8vZi84/L2Y4Y2RhZDJlOTA3/YWIxOWIzODQ5NDc3/NDJjOGQ3ZGM5ZWQ4/YTlmNjIucG5n.jpeg 2x" media="(min-width: 669px)">
            <source srcset="https://img-c.vavada-cdn.net/VrX0HKgId3AmrX_cjzj_92qrWiJg058v-QJN_Yux-9U/rs:fill/w:216/h:162/bG9jYWw6Ly8vZi84/L2Y4Y2RhZDJlOTA3/YWIxOWIzODQ5NDc3/NDJjOGQ3ZGM5ZWQ4/YTlmNjIucG5n.jpeg, https://img-c.vavada-cdn.net/ZhzctMwdUNo8655FwpRqAjC2DUm1rKbWXTDyR-rYK_8/rs:fill/w:432/h:324/bG9jYWw6Ly8vZi84/L2Y4Y2RhZDJlOTA3/YWIxOWIzODQ5NDc3/NDJjOGQ3ZGM5ZWQ4/YTlmNjIucG5n.jpeg 2x">
            <img class="gamecard_img" src="https://img-c.vavada-cdn.net/ODmfX61HvCEQHbA-mbYST8UvEm03k4SH0VUSJ5ThHRo/rs:fill/w:232/h:174/bG9jYWw6Ly8vZi84/L2Y4Y2RhZDJlOTA3/YWIxOWIzODQ5NDc3/NDJjOGQ3ZGM5ZWQ4/YTlmNjIucG5n.jpeg" loading="lazy"/>
        </picture>
    </div>

    <div class="gamecard_title">
        Duck Hunters
    </div>
</div>

    </li>
                        
    <li class="game-catalog_list-item">
        
<div class="gamecard  "
        data-ajax="favorite_gamecard" data-gamecard="show">
    <div class="gamecard_window">
        <ul class="gamecard_flags">
                                                                        <li class="game_flag game_flag_favorite">
                <img src="https://static-c.vavada-cdn.net/img/icons/icon_flags/icon_flag_favorite.1dddb2ef0173b0b647089838e22c25b6.svg"/>
            </li>
        </ul>

        <div class="overlay">
            
            <div class="overlay_background "></div>
            
                        <div class="gamecard_links ">
                                    <a class="gamecard_play btn_approve_small snowplow_link" href="/ru/games/crown-coins/play">
                        <span>Играть</span>
                    </a>
                                                                    <div class="gamecard_bottom_links">
                                                    <a class="gamecard_demo snowplow_link" href="/ru/games/crown-coins/demo">
                                <span>Демо</span>
                            </a>
                                                                    </div>
                            </div>
            
        </div>

        <picture>
            <source srcset="https://img-c.vavada-cdn.net/XO9c9WegnxxaJPdmBtiYYpc2vLtK8qm8s6qLmvmq-MI/rs:fill/w:220/h:165/bG9jYWw6Ly8vOS9h/LzlhNzY0YjliYmZj/ZmE1NjFjNTkyNmUw/OTVhNGMyNGQyMDli/M2MwMjEuanBn.jpeg, https://img-c.vavada-cdn.net/Mx8oTxoaQ4NIJ_nZ7bHstiL-1BfbFsmGVFnfv-RY9Ow/rs:fill/w:440/h:330/bG9jYWw6Ly8vOS9h/LzlhNzY0YjliYmZj/ZmE1NjFjNTkyNmUw/OTVhNGMyNGQyMDli/M2MwMjEuanBn.jpeg 2x" media="(min-width: 1025px)">
            <source srcset="https://img-c.vavada-cdn.net/gu9YWg9u69iR7vI2qVYAtBXpnTtjUJnE-5uVP9Ox-1Q/rs:fill/w:232/h:174/bG9jYWw6Ly8vOS9h/LzlhNzY0YjliYmZj/ZmE1NjFjNTkyNmUw/OTVhNGMyNGQyMDli/M2MwMjEuanBn.jpeg, https://img-c.vavada-cdn.net/d9am1JUMQoDm3VeXxfbImD270pjBGgjVl2PaZ6LNLtg/rs:fill/w:464/h:348/bG9jYWw6Ly8vOS9h/LzlhNzY0YjliYmZj/ZmE1NjFjNTkyNmUw/OTVhNGMyNGQyMDli/M2MwMjEuanBn.jpeg 2x" media="(min-width: 669px)">
            <source srcset="https://img-c.vavada-cdn.net/9TGCjeoz304Hkvp-LIgP4XeC5mjQ4Qd1jM7kqnzO7zE/rs:fill/w:216/h:162/bG9jYWw6Ly8vOS9h/LzlhNzY0YjliYmZj/ZmE1NjFjNTkyNmUw/OTVhNGMyNGQyMDli/M2MwMjEuanBn.jpeg, https://img-c.vavada-cdn.net/vDoOQgJHgFZUceVd2t3CMYMowiqLm7_LsjnxZOotLoA/rs:fill/w:432/h:324/bG9jYWw6Ly8vOS9h/LzlhNzY0YjliYmZj/ZmE1NjFjNTkyNmUw/OTVhNGMyNGQyMDli/M2MwMjEuanBn.jpeg 2x">
            <img class="gamecard_img" src="https://img-c.vavada-cdn.net/gu9YWg9u69iR7vI2qVYAtBXpnTtjUJnE-5uVP9Ox-1Q/rs:fill/w:232/h:174/bG9jYWw6Ly8vOS9h/LzlhNzY0YjliYmZj/ZmE1NjFjNTkyNmUw/OTVhNGMyNGQyMDli/M2MwMjEuanBn.jpeg" loading="lazy"/>
        </picture>
    </div>

    <div class="gamecard_title">
        Crown Coins
    </div>
</div>

    </li>
                        
    <li class="game-catalog_list-item">
        
<div class="gamecard  "
        data-ajax="favorite_gamecard" data-gamecard="show">
    <div class="gamecard_window">
        <ul class="gamecard_flags">
                                                                        <li class="game_flag game_flag_favorite">
                <img src="https://static-c.vavada-cdn.net/img/icons/icon_flags/icon_flag_favorite.1dddb2ef0173b0b647089838e22c25b6.svg"/>
            </li>
        </ul>

        <div class="overlay">
            
            <div class="overlay_background "></div>
            
                        <div class="gamecard_links ">
                                    <a class="gamecard_play btn_approve_small snowplow_link" href="/ru/games/sweet-bonanza-2500/play">
                        <span>Играть</span>
                    </a>
                                                                    <div class="gamecard_bottom_links">
                                                    <a class="gamecard_demo snowplow_link" href="/ru/games/sweet-bonanza-2500/demo">
                                <span>Демо</span>
                            </a>
                                                                    </div>
                            </div>
            
        </div>

        <picture>
            <source srcset="https://img-c.vavada-cdn.net/WmEzxNHmEbg5SIf_ns6FE1Gjq4296h6QCmyMFOfNxGY/rs:fill/w:220/h:165/bG9jYWw6Ly8vOC8y/LzgyMjNhZjg2OTc0/ODIyMWZmNDg4ZTcz/ODZiZDEzZmJlZjRh/MmM3Y2EucG5n.jpeg, https://img-c.vavada-cdn.net/ZY2xazk_07TQMw5BZHWtH-8_uGDUmgl1wUYhw8zSauM/rs:fill/w:440/h:330/bG9jYWw6Ly8vOC8y/LzgyMjNhZjg2OTc0/ODIyMWZmNDg4ZTcz/ODZiZDEzZmJlZjRh/MmM3Y2EucG5n.jpeg 2x" media="(min-width: 1025px)">
            <source srcset="https://img-c.vavada-cdn.net/7iuljRgl0U3snI1jJZ0X6a1vjXL-vg-Fz-7dcDcan6o/rs:fill/w:232/h:174/bG9jYWw6Ly8vOC8y/LzgyMjNhZjg2OTc0/ODIyMWZmNDg4ZTcz/ODZiZDEzZmJlZjRh/MmM3Y2EucG5n.jpeg, https://img-c.vavada-cdn.net/ynonxdQp2XRse8EzWPkwRuu-D2712CNVrRQ6k7Qath4/rs:fill/w:464/h:348/bG9jYWw6Ly8vOC8y/LzgyMjNhZjg2OTc0/ODIyMWZmNDg4ZTcz/ODZiZDEzZmJlZjRh/MmM3Y2EucG5n.jpeg 2x" media="(min-width: 669px)">
            <source srcset="https://img-c.vavada-cdn.net/94wU8PGp1tyGkqfFiAd_Ng2yY5kPfQaealMQC-YKMgI/rs:fill/w:216/h:162/bG9jYWw6Ly8vOC8y/LzgyMjNhZjg2OTc0/ODIyMWZmNDg4ZTcz/ODZiZDEzZmJlZjRh/MmM3Y2EucG5n.jpeg, https://img-c.vavada-cdn.net/9CdqZZT5SfhzjfUIdhrlEokqUGh0YxNidHhilQYz2Tg/rs:fill/w:432/h:324/bG9jYWw6Ly8vOC8y/LzgyMjNhZjg2OTc0/ODIyMWZmNDg4ZTcz/ODZiZDEzZmJlZjRh/MmM3Y2EucG5n.jpeg 2x">
            <img class="gamecard_img" src="https://img-c.vavada-cdn.net/7iuljRgl0U3snI1jJZ0X6a1vjXL-vg-Fz-7dcDcan6o/rs:fill/w:232/h:174/bG9jYWw6Ly8vOC8y/LzgyMjNhZjg2OTc0/ODIyMWZmNDg4ZTcz/ODZiZDEzZmJlZjRh/MmM3Y2EucG5n.jpeg" loading="lazy"/>
        </picture>
    </div>

    <div class="gamecard_title">
        Sweet Bonanza 2500
    </div>
</div>

    </li>
                        
    <li class="game-catalog_list-item">
        
<div class="gamecard  "
        data-ajax="favorite_gamecard" data-gamecard="show">
    <div class="gamecard_window">
        <ul class="gamecard_flags">
                                                                        <li class="game_flag game_flag_favorite">
                <img src="https://static-c.vavada-cdn.net/img/icons/icon_flags/icon_flag_favorite.1dddb2ef0173b0b647089838e22c25b6.svg"/>
            </li>
        </ul>

        <div class="overlay">
            
            <div class="overlay_background "></div>
            
                        <div class="gamecard_links ">
                                    <a class="gamecard_play btn_approve_small snowplow_link" href="/ru/games/wild-bandito/play">
                        <span>Играть</span>
                    </a>
                                                            </div>
            
        </div>

        <picture>
            <source srcset="https://img-c.vavada-cdn.net/Gr9JG1bJPTjjQ5riyNwUDEz4T7nfxKc3RB2T4zUymUQ/rs:fill/w:220/h:165/bG9jYWw6Ly8vYy9l/L2NlMzcxNzBlMzFi/YTA0MWM0ZWFkZWRl/NGViZmQ0NTEyMmQw/MThmZGEuanBn.jpeg, https://img-c.vavada-cdn.net/uWNJO76SqYD9wCVBDLPfCAVZzzBCoWisIyz1HDNd_bM/rs:fill/w:440/h:330/bG9jYWw6Ly8vYy9l/L2NlMzcxNzBlMzFi/YTA0MWM0ZWFkZWRl/NGViZmQ0NTEyMmQw/MThmZGEuanBn.jpeg 2x" media="(min-width: 1025px)">
            <source srcset="https://img-c.vavada-cdn.net/mbklQI0klQsmmMDLpLNT0mOfrqTipYiIo9P2g9HdgSg/rs:fill/w:232/h:174/bG9jYWw6Ly8vYy9l/L2NlMzcxNzBlMzFi/YTA0MWM0ZWFkZWRl/NGViZmQ0NTEyMmQw/MThmZGEuanBn.jpeg, https://img-c.vavada-cdn.net/u-I0OTdzQyPDi64YLZy9SrgCIue2XFXCH77MsHhefHE/rs:fill/w:464/h:348/bG9jYWw6Ly8vYy9l/L2NlMzcxNzBlMzFi/YTA0MWM0ZWFkZWRl/NGViZmQ0NTEyMmQw/MThmZGEuanBn.jpeg 2x" media="(min-width: 669px)">
            <source srcset="https://img-c.vavada-cdn.net/Qn_kD7t6V8hdAnZ3MwtTSBuq1_ewI5l53D6bhbR8jaE/rs:fill/w:216/h:162/bG9jYWw6Ly8vYy9l/L2NlMzcxNzBlMzFi/YTA0MWM0ZWFkZWRl/NGViZmQ0NTEyMmQw/MThmZGEuanBn.jpeg, https://img-c.vavada-cdn.net/NXHRsUmdmEXwjNEl7376Y2yOqijZ1e3LxibiZnnWWtg/rs:fill/w:432/h:324/bG9jYWw6Ly8vYy9l/L2NlMzcxNzBlMzFi/YTA0MWM0ZWFkZWRl/NGViZmQ0NTEyMmQw/MThmZGEuanBn.jpeg 2x">
            <img class="gamecard_img" src="https://img-c.vavada-cdn.net/mbklQI0klQsmmMDLpLNT0mOfrqTipYiIo9P2g9HdgSg/rs:fill/w:232/h:174/bG9jYWw6Ly8vYy9l/L2NlMzcxNzBlMzFi/YTA0MWM0ZWFkZWRl/NGViZmQ0NTEyMmQw/MThmZGEuanBn.jpeg" loading="lazy"/>
        </picture>
    </div>

    <div class="gamecard_title">
        Wild Bandito
    </div>
</div>

    </li>
                        
    <li class="game-catalog_list-item">
        
<div class="gamecard  "
        data-ajax="favorite_gamecard" data-gamecard="show">
    <div class="gamecard_window">
        <ul class="gamecard_flags">
                                                                        <li class="game_flag game_flag_favorite">
                <img src="https://static-c.vavada-cdn.net/img/icons/icon_flags/icon_flag_favorite.1dddb2ef0173b0b647089838e22c25b6.svg"/>
            </li>
        </ul>

        <div class="overlay">
            
            <div class="overlay_background "></div>
            
                        <div class="gamecard_links ">
                                    <a class="gamecard_play btn_approve_small snowplow_link" href="/ru/games/mummyland-treasures/play">
                        <span>Играть</span>
                    </a>
                                                                    <div class="gamecard_bottom_links">
                                                    <a class="gamecard_demo snowplow_link" href="/ru/games/mummyland-treasures/demo">
                                <span>Демо</span>
                            </a>
                                                                    </div>
                            </div>
            
        </div>

        <picture>
            <source srcset="https://img-c.vavada-cdn.net/5HVkinsxu8VUJ4b_TomHy_j4LVPFkZzF_JDR9u0btd4/rs:fill/w:220/h:165/bG9jYWw6Ly8vNi9m/LzZmOGY5ZDcxNGNh/ZTUwN2M4MmZkNjgz/MDEzNWI1ZGFmNzU3/ZTYyMTguanBn.jpeg, https://img-c.vavada-cdn.net/g5kKKK8q4XkkHwm6k282eUY1gjaEFuJxvpR9oPTOiGI/rs:fill/w:440/h:330/bG9jYWw6Ly8vNi9m/LzZmOGY5ZDcxNGNh/ZTUwN2M4MmZkNjgz/MDEzNWI1ZGFmNzU3/ZTYyMTguanBn.jpeg 2x" media="(min-width: 1025px)">
            <source srcset="https://img-c.vavada-cdn.net/DB5HF93k9T5QphPXFTvBP37yKffBrZ7K2yZh0jy9OF4/rs:fill/w:232/h:174/bG9jYWw6Ly8vNi9m/LzZmOGY5ZDcxNGNh/ZTUwN2M4MmZkNjgz/MDEzNWI1ZGFmNzU3/ZTYyMTguanBn.jpeg, https://img-c.vavada-cdn.net/M8xJ44N9HtF10tHGcO6JfLfi_5gVVNAwtYh9kq4drOA/rs:fill/w:464/h:348/bG9jYWw6Ly8vNi9m/LzZmOGY5ZDcxNGNh/ZTUwN2M4MmZkNjgz/MDEzNWI1ZGFmNzU3/ZTYyMTguanBn.jpeg 2x" media="(min-width: 669px)">
            <source srcset="https://img-c.vavada-cdn.net/ONXhiJakstmutCfwNpE0zywg7disEwCteWTXyVYP1m8/rs:fill/w:216/h:162/bG9jYWw6Ly8vNi9m/LzZmOGY5ZDcxNGNh/ZTUwN2M4MmZkNjgz/MDEzNWI1ZGFmNzU3/ZTYyMTguanBn.jpeg, https://img-c.vavada-cdn.net/70eB1kXYwq194it7ay1mivZJS7GmPjo0BQxXVNQMmdc/rs:fill/w:432/h:324/bG9jYWw6Ly8vNi9m/LzZmOGY5ZDcxNGNh/ZTUwN2M4MmZkNjgz/MDEzNWI1ZGFmNzU3/ZTYyMTguanBn.jpeg 2x">
            <img class="gamecard_img" src="https://img-c.vavada-cdn.net/DB5HF93k9T5QphPXFTvBP37yKffBrZ7K2yZh0jy9OF4/rs:fill/w:232/h:174/bG9jYWw6Ly8vNi9m/LzZmOGY5ZDcxNGNh/ZTUwN2M4MmZkNjgz/MDEzNWI1ZGFmNzU3/ZTYyMTguanBn.jpeg" loading="lazy"/>
        </picture>
    </div>

    <div class="gamecard_title">
        Mummyland Treasures
    </div>
</div>

    </li>
                        
    <li class="game-catalog_list-item">
        
<div class="gamecard  "
        data-ajax="favorite_gamecard" data-gamecard="show">
    <div class="gamecard_window">
        <ul class="gamecard_flags">
                                                                        <li class="game_flag game_flag_favorite">
                <img src="https://static-c.vavada-cdn.net/img/icons/icon_flags/icon_flag_favorite.1dddb2ef0173b0b647089838e22c25b6.svg"/>
            </li>
        </ul>

        <div class="overlay">
            
            <div class="overlay_background "></div>
            
                        <div class="gamecard_links ">
                                    <a class="gamecard_play btn_approve_small snowplow_link" href="/ru/games/le-bandit/play">
                        <span>Играть</span>
                    </a>
                                                                    <div class="gamecard_bottom_links">
                                                    <a class="gamecard_demo snowplow_link" href="/ru/games/le-bandit/demo">
                                <span>Демо</span>
                            </a>
                                                                    </div>
                            </div>
            
        </div>

        <picture>
            <source srcset="https://img-c.vavada-cdn.net/6AZIk2dE5IXorVMVOfJYQA5qG0Ykfs69N2PMQX2cWxU/rs:fill/w:220/h:165/bG9jYWw6Ly8vMi9l/LzJlMmRmZTBmMGUx/NmIzNzEzYWM3Mjcy/MjlkZWZiM2E1ZGQy/YmJiNTguanBn.jpeg, https://img-c.vavada-cdn.net/Gd3cghx_OKPWxzA1u_R3RvRSAwtPaJGDrn_GDH3xr0Q/rs:fill/w:440/h:330/bG9jYWw6Ly8vMi9l/LzJlMmRmZTBmMGUx/NmIzNzEzYWM3Mjcy/MjlkZWZiM2E1ZGQy/YmJiNTguanBn.jpeg 2x" media="(min-width: 1025px)">
            <source srcset="https://img-c.vavada-cdn.net/EvsNgxnY3Yz-BGFjwDXFwLzrg18uEdArOBrmJJXfLF4/rs:fill/w:232/h:174/bG9jYWw6Ly8vMi9l/LzJlMmRmZTBmMGUx/NmIzNzEzYWM3Mjcy/MjlkZWZiM2E1ZGQy/YmJiNTguanBn.jpeg, https://img-c.vavada-cdn.net/vG5h2ty690FE_Exp0OxyRPhOepD0SEgY1s91XhZC9wY/rs:fill/w:464/h:348/bG9jYWw6Ly8vMi9l/LzJlMmRmZTBmMGUx/NmIzNzEzYWM3Mjcy/MjlkZWZiM2E1ZGQy/YmJiNTguanBn.jpeg 2x" media="(min-width: 669px)">
            <source srcset="https://img-c.vavada-cdn.net/-iTI_bnl6tlRrnBuxqIYmG_MGB1Tq_4_H5oIy-qLa5Y/rs:fill/w:216/h:162/bG9jYWw6Ly8vMi9l/LzJlMmRmZTBmMGUx/NmIzNzEzYWM3Mjcy/MjlkZWZiM2E1ZGQy/YmJiNTguanBn.jpeg, https://img-c.vavada-cdn.net/NqXCqB_qVnWxX5VmkwrcVxnLM2YP_pgcHZTAJ2cIM5M/rs:fill/w:432/h:324/bG9jYWw6Ly8vMi9l/LzJlMmRmZTBmMGUx/NmIzNzEzYWM3Mjcy/MjlkZWZiM2E1ZGQy/YmJiNTguanBn.jpeg 2x">
            <img class="gamecard_img" src="https://img-c.vavada-cdn.net/EvsNgxnY3Yz-BGFjwDXFwLzrg18uEdArOBrmJJXfLF4/rs:fill/w:232/h:174/bG9jYWw6Ly8vMi9l/LzJlMmRmZTBmMGUx/NmIzNzEzYWM3Mjcy/MjlkZWZiM2E1ZGQy/YmJiNTguanBn.jpeg" loading="lazy"/>
        </picture>
    </div>

    <div class="gamecard_title">
        Le Bandit
    </div>
</div>

    </li>
                        
    <li class="game-catalog_list-item">
        
<div class="gamecard  "
        data-ajax="favorite_gamecard" data-gamecard="show">
    <div class="gamecard_window">
        <ul class="gamecard_flags">
                                                                        <li class="game_flag game_flag_favorite">
                <img src="https://static-c.vavada-cdn.net/img/icons/icon_flags/icon_flag_favorite.1dddb2ef0173b0b647089838e22c25b6.svg"/>
            </li>
        </ul>

        <div class="overlay">
            
            <div class="overlay_background "></div>
            
                        <div class="gamecard_links ">
                                    <a class="gamecard_play btn_approve_small snowplow_link" href="/ru/games/sweet-bonanza-1000/play">
                        <span>Играть</span>
                    </a>
                                                                    <div class="gamecard_bottom_links">
                                                    <a class="gamecard_demo snowplow_link" href="/ru/games/sweet-bonanza-1000/demo">
                                <span>Демо</span>
                            </a>
                                                                    </div>
                            </div>
            
        </div>

        <picture>
            <source srcset="https://img-c.vavada-cdn.net/yrUdTbpPVAfeP1xONmLgK31e7vJ5-q9nq61frhK9x1A/rs:fill/w:220/h:165/bG9jYWw6Ly8vZi83/L2Y3OGQ4ODM4Mzlh/M2YwYWExZTFiNThh/OTA1NDU0MWViMjYz/Nzc0OGMucG5n.jpeg, https://img-c.vavada-cdn.net/LIZW3hxejbgWig8aiWduNb2kqvKaKhrkxyfbuMO97z8/rs:fill/w:440/h:330/bG9jYWw6Ly8vZi83/L2Y3OGQ4ODM4Mzlh/M2YwYWExZTFiNThh/OTA1NDU0MWViMjYz/Nzc0OGMucG5n.jpeg 2x" media="(min-width: 1025px)">
            <source srcset="https://img-c.vavada-cdn.net/9jH_gLE5BlTTYM8AfEKPp3NiCryjJ9_Y5q6UwNRHydw/rs:fill/w:232/h:174/bG9jYWw6Ly8vZi83/L2Y3OGQ4ODM4Mzlh/M2YwYWExZTFiNThh/OTA1NDU0MWViMjYz/Nzc0OGMucG5n.jpeg, https://img-c.vavada-cdn.net/Q2s2Psezt6iJiCeJLpRzg8nbG-kEJdu1iyx2ytxCTm4/rs:fill/w:464/h:348/bG9jYWw6Ly8vZi83/L2Y3OGQ4ODM4Mzlh/M2YwYWExZTFiNThh/OTA1NDU0MWViMjYz/Nzc0OGMucG5n.jpeg 2x" media="(min-width: 669px)">
            <source srcset="https://img-c.vavada-cdn.net/ohRzB-KWcQKmALGCI3l8U8mHIcKqT4zr35Qxr5Q-0wA/rs:fill/w:216/h:162/bG9jYWw6Ly8vZi83/L2Y3OGQ4ODM4Mzlh/M2YwYWExZTFiNThh/OTA1NDU0MWViMjYz/Nzc0OGMucG5n.jpeg, https://img-c.vavada-cdn.net/YCi9ltDgeNL_PB72hdNSAlsOsEkhSBe0ig4yAFT8W8E/rs:fill/w:432/h:324/bG9jYWw6Ly8vZi83/L2Y3OGQ4ODM4Mzlh/M2YwYWExZTFiNThh/OTA1NDU0MWViMjYz/Nzc0OGMucG5n.jpeg 2x">
            <img class="gamecard_img" src="https://img-c.vavada-cdn.net/9jH_gLE5BlTTYM8AfEKPp3NiCryjJ9_Y5q6UwNRHydw/rs:fill/w:232/h:174/bG9jYWw6Ly8vZi83/L2Y3OGQ4ODM4Mzlh/M2YwYWExZTFiNThh/OTA1NDU0MWViMjYz/Nzc0OGMucG5n.jpeg" loading="lazy"/>
        </picture>
    </div>

    <div class="gamecard_title">
        Sweet Bonanza 1000
    </div>
</div>

    </li>
                        
    <li class="game-catalog_list-item">
        
<div class="gamecard  "
        data-ajax="favorite_gamecard" data-gamecard="show">
    <div class="gamecard_window">
        <ul class="gamecard_flags">
                                                                        <li class="game_flag game_flag_favorite">
                <img src="https://static-c.vavada-cdn.net/img/icons/icon_flags/icon_flag_favorite.1dddb2ef0173b0b647089838e22c25b6.svg"/>
            </li>
        </ul>

        <div class="overlay">
            
            <div class="overlay_background "></div>
            
                        <div class="gamecard_links ">
                                    <a class="gamecard_play btn_approve_small snowplow_link" href="/ru/games/fortune-coins-2/play">
                        <span>Играть</span>
                    </a>
                                                                    <div class="gamecard_bottom_links">
                                                    <a class="gamecard_demo snowplow_link" href="/ru/games/fortune-coins-2/demo">
                                <span>Демо</span>
                            </a>
                                                                    </div>
                            </div>
            
        </div>

        <picture>
            <source srcset="https://img-c.vavada-cdn.net/sxN9bT7cnPVv_qxmPUrd8_nzONp2q0GJBszj6uPeCNo/rs:fill/w:220/h:165/bG9jYWw6Ly8vNC85/LzQ5ODA0ZmY3YzI2/YWM1YTQ0YmU4ODQx/YjQ0OGIxMGU4ZDM0/Njk0M2UuanBn.jpeg, https://img-c.vavada-cdn.net/yJSurXr6nPcpBmGK4lSJSmOSf0G05u2h_TIbhob6xM0/rs:fill/w:440/h:330/bG9jYWw6Ly8vNC85/LzQ5ODA0ZmY3YzI2/YWM1YTQ0YmU4ODQx/YjQ0OGIxMGU4ZDM0/Njk0M2UuanBn.jpeg 2x" media="(min-width: 1025px)">
            <source srcset="https://img-c.vavada-cdn.net/Ca4pIj2pPrgOSPwJRJ2vwb9PAzuDn-9ZRcbN2wLgk9I/rs:fill/w:232/h:174/bG9jYWw6Ly8vNC85/LzQ5ODA0ZmY3YzI2/YWM1YTQ0YmU4ODQx/YjQ0OGIxMGU4ZDM0/Njk0M2UuanBn.jpeg, https://img-c.vavada-cdn.net/nHdtzPsreLzj1mvOgHT2NX8FEyuF4jtFJC2fLrUXHzs/rs:fill/w:464/h:348/bG9jYWw6Ly8vNC85/LzQ5ODA0ZmY3YzI2/YWM1YTQ0YmU4ODQx/YjQ0OGIxMGU4ZDM0/Njk0M2UuanBn.jpeg 2x" media="(min-width: 669px)">
            <source srcset="https://img-c.vavada-cdn.net/ORL-23LayyzUJrwb1v_cAGEa4fdvlAVW48rsyHqHYIo/rs:fill/w:216/h:162/bG9jYWw6Ly8vNC85/LzQ5ODA0ZmY3YzI2/YWM1YTQ0YmU4ODQx/YjQ0OGIxMGU4ZDM0/Njk0M2UuanBn.jpeg, https://img-c.vavada-cdn.net/EU1z_Qk_vQpv9ZmHhccPqcrdV-uMJJ0jVjbF9oD8Mr4/rs:fill/w:432/h:324/bG9jYWw6Ly8vNC85/LzQ5ODA0ZmY3YzI2/YWM1YTQ0YmU4ODQx/YjQ0OGIxMGU4ZDM0/Njk0M2UuanBn.jpeg 2x">
            <img class="gamecard_img" src="https://img-c.vavada-cdn.net/Ca4pIj2pPrgOSPwJRJ2vwb9PAzuDn-9ZRcbN2wLgk9I/rs:fill/w:232/h:174/bG9jYWw6Ly8vNC85/LzQ5ODA0ZmY3YzI2/YWM1YTQ0YmU4ODQx/YjQ0OGIxMGU4ZDM0/Njk0M2UuanBn.jpeg" loading="lazy"/>
        </picture>
    </div>

    <div class="gamecard_title">
        Fortune Coins 2
    </div>
</div>

    </li>
                        
    <li class="game-catalog_list-item">
        
<div class="gamecard  "
        data-ajax="favorite_gamecard" data-gamecard="show">
    <div class="gamecard_window">
        <ul class="gamecard_flags">
                                                                        <li class="game_flag game_flag_favorite">
                <img src="https://static-c.vavada-cdn.net/img/icons/icon_flags/icon_flag_favorite.1dddb2ef0173b0b647089838e22c25b6.svg"/>
            </li>
        </ul>

        <div class="overlay">
            
            <div class="overlay_background "></div>
            
                        <div class="gamecard_links ">
                                    <a class="gamecard_play btn_approve_small snowplow_link" href="/ru/games/the-big-dog-house/play">
                        <span>Играть</span>
                    </a>
                                                                    <div class="gamecard_bottom_links">
                                                    <a class="gamecard_demo snowplow_link" href="/ru/games/the-big-dog-house/demo">
                                <span>Демо</span>
                            </a>
                                                                    </div>
                            </div>
            
        </div>

        <picture>
            <source srcset="https://img-c.vavada-cdn.net/vSWZx3kONhg7Gq-eo3vKa_ayK01Ew695_05Vn85Oiio/rs:fill/w:220/h:165/bG9jYWw6Ly8vYi9h/L2JhMzIzMDFkNWJj/NWVlODExNTE0Yjlj/ODk3NzdiMzNkNGRi/OGZiNzYucG5n.jpeg, https://img-c.vavada-cdn.net/aHuJ60O3x7tVz27laFN2UW4I8RIvp-LP5MYt7yhy1lc/rs:fill/w:440/h:330/bG9jYWw6Ly8vYi9h/L2JhMzIzMDFkNWJj/NWVlODExNTE0Yjlj/ODk3NzdiMzNkNGRi/OGZiNzYucG5n.jpeg 2x" media="(min-width: 1025px)">
            <source srcset="https://img-c.vavada-cdn.net/9bUk2PI1wNhXZNxa-WF2xc3Oy5qUgXltigG3uanWPv8/rs:fill/w:232/h:174/bG9jYWw6Ly8vYi9h/L2JhMzIzMDFkNWJj/NWVlODExNTE0Yjlj/ODk3NzdiMzNkNGRi/OGZiNzYucG5n.jpeg, https://img-c.vavada-cdn.net/BWr1iw7tYd3yQWaGkxj-FG9wOPWpg5uQI9DJqoCPsOs/rs:fill/w:464/h:348/bG9jYWw6Ly8vYi9h/L2JhMzIzMDFkNWJj/NWVlODExNTE0Yjlj/ODk3NzdiMzNkNGRi/OGZiNzYucG5n.jpeg 2x" media="(min-width: 669px)">
            <source srcset="https://img-c.vavada-cdn.net/Ez8hnvavvSmfeH5u83YJjHeporBIHwNUuMhyc5OGrrQ/rs:fill/w:216/h:162/bG9jYWw6Ly8vYi9h/L2JhMzIzMDFkNWJj/NWVlODExNTE0Yjlj/ODk3NzdiMzNkNGRi/OGZiNzYucG5n.jpeg, https://img-c.vavada-cdn.net/uEiTufBtG1DJLeMiVLWeLP38GB2eFAKx5BNYOp6wckc/rs:fill/w:432/h:324/bG9jYWw6Ly8vYi9h/L2JhMzIzMDFkNWJj/NWVlODExNTE0Yjlj/ODk3NzdiMzNkNGRi/OGZiNzYucG5n.jpeg 2x">
            <img class="gamecard_img" src="https://img-c.vavada-cdn.net/9bUk2PI1wNhXZNxa-WF2xc3Oy5qUgXltigG3uanWPv8/rs:fill/w:232/h:174/bG9jYWw6Ly8vYi9h/L2JhMzIzMDFkNWJj/NWVlODExNTE0Yjlj/ODk3NzdiMzNkNGRi/OGZiNzYucG5n.jpeg" loading="lazy"/>
        </picture>
    </div>

    <div class="gamecard_title">
        The Big Dog House
    </div>
</div>

    </li>
                        
    <li class="game-catalog_list-item">
        
<div class="gamecard  "
        data-ajax="favorite_gamecard" data-gamecard="show">
    <div class="gamecard_window">
        <ul class="gamecard_flags">
                                                                        <li class="game_flag game_flag_favorite">
                <img src="https://static-c.vavada-cdn.net/img/icons/icon_flags/icon_flag_favorite.1dddb2ef0173b0b647089838e22c25b6.svg"/>
            </li>
        </ul>

        <div class="overlay">
            
            <div class="overlay_background "></div>
            
                        <div class="gamecard_links ">
                                    <a class="gamecard_play btn_approve_small snowplow_link" href="/ru/games/zeus-vs-hades-gods-of-war-250/play">
                        <span>Играть</span>
                    </a>
                                                                    <div class="gamecard_bottom_links">
                                                    <a class="gamecard_demo snowplow_link" href="/ru/games/zeus-vs-hades-gods-of-war-250/demo">
                                <span>Демо</span>
                            </a>
                                                                    </div>
                            </div>
            
        </div>

        <picture>
            <source srcset="https://img-c.vavada-cdn.net/QS-X5Kto0Lb1iRSrApJDo4YHnkb8jyeS6r9a4FEVqDg/rs:fill/w:220/h:165/bG9jYWw6Ly8vYS81/L2E1ODdkNWFjYjFm/ZmQ5OWM4M2U0ZDJh/ZjE0M2Y0NTY2NjJl/ZGJkNWQucG5n.jpeg, https://img-c.vavada-cdn.net/8mm6EzocGPLck_9qV10aL4j2KjZX901qLyc1mjgvsUQ/rs:fill/w:440/h:330/bG9jYWw6Ly8vYS81/L2E1ODdkNWFjYjFm/ZmQ5OWM4M2U0ZDJh/ZjE0M2Y0NTY2NjJl/ZGJkNWQucG5n.jpeg 2x" media="(min-width: 1025px)">
            <source srcset="https://img-c.vavada-cdn.net/0k9hjQj-ff1Gvvt7ia1TQAnkieZvm73MS_eulhVWSkE/rs:fill/w:232/h:174/bG9jYWw6Ly8vYS81/L2E1ODdkNWFjYjFm/ZmQ5OWM4M2U0ZDJh/ZjE0M2Y0NTY2NjJl/ZGJkNWQucG5n.jpeg, https://img-c.vavada-cdn.net/uXKw_gQUIetkVB2JjwrXBDwgeIt29rleYwaTbvjKq1A/rs:fill/w:464/h:348/bG9jYWw6Ly8vYS81/L2E1ODdkNWFjYjFm/ZmQ5OWM4M2U0ZDJh/ZjE0M2Y0NTY2NjJl/ZGJkNWQucG5n.jpeg 2x" media="(min-width: 669px)">
            <source srcset="https://img-c.vavada-cdn.net/nkSCgP8zSbsBUGCFjtBYztp4tNjxvpaxMi65y191Cb8/rs:fill/w:216/h:162/bG9jYWw6Ly8vYS81/L2E1ODdkNWFjYjFm/ZmQ5OWM4M2U0ZDJh/ZjE0M2Y0NTY2NjJl/ZGJkNWQucG5n.jpeg, https://img-c.vavada-cdn.net/IaO5m5Jwd4_UGvo4f6JNqjS4fYWQgbiHVLUaTCqJCSU/rs:fill/w:432/h:324/bG9jYWw6Ly8vYS81/L2E1ODdkNWFjYjFm/ZmQ5OWM4M2U0ZDJh/ZjE0M2Y0NTY2NjJl/ZGJkNWQucG5n.jpeg 2x">
            <img class="gamecard_img" src="https://img-c.vavada-cdn.net/0k9hjQj-ff1Gvvt7ia1TQAnkieZvm73MS_eulhVWSkE/rs:fill/w:232/h:174/bG9jYWw6Ly8vYS81/L2E1ODdkNWFjYjFm/ZmQ5OWM4M2U0ZDJh/ZjE0M2Y0NTY2NjJl/ZGJkNWQucG5n.jpeg" loading="lazy"/>
        </picture>
    </div>

    <div class="gamecard_title">
        Zeus vs Hades – Gods of War 250
    </div>
</div>

    </li>
                        
    <li class="game-catalog_list-item">
        
<div class="gamecard  "
        data-ajax="favorite_gamecard" data-gamecard="show">
    <div class="gamecard_window">
        <ul class="gamecard_flags">
                                                                        <li class="game_flag game_flag_favorite">
                <img src="https://static-c.vavada-cdn.net/img/icons/icon_flags/icon_flag_favorite.1dddb2ef0173b0b647089838e22c25b6.svg"/>
            </li>
        </ul>

        <div class="overlay">
            
            <div class="overlay_background "></div>
            
                        <div class="gamecard_links ">
                                    <a class="gamecard_play btn_approve_small snowplow_link" href="/ru/games/sweet_bonanza_super_scatter/play">
                        <span>Играть</span>
                    </a>
                                                                    <div class="gamecard_bottom_links">
                                                    <a class="gamecard_demo snowplow_link" href="/ru/games/sweet_bonanza_super_scatter/demo">
                                <span>Демо</span>
                            </a>
                                                                    </div>
                            </div>
            
        </div>

        <picture>
            <source srcset="https://img-c.vavada-cdn.net/qlIaL_0rwTbwM6tNI7Pdx1tnFvCWlzP_YVvR9emywpg/rs:fill/w:220/h:165/bG9jYWw6Ly8vZS8y/L2UyNDFlOGI1MGU4/NTlhNmIwZTQ2MTJm/YWViNzIyOWM0Zjdk/Yzg1ZWIuanBn.jpeg, https://img-c.vavada-cdn.net/-wVdU6NM66jE7RqXqas7StvklHgteZN98joW6ybV1_g/rs:fill/w:440/h:330/bG9jYWw6Ly8vZS8y/L2UyNDFlOGI1MGU4/NTlhNmIwZTQ2MTJm/YWViNzIyOWM0Zjdk/Yzg1ZWIuanBn.jpeg 2x" media="(min-width: 1025px)">
            <source srcset="https://img-c.vavada-cdn.net/yVnjfObEM8A6wYZGKrkC4sqITXSu3770V_-3UItWOWc/rs:fill/w:232/h:174/bG9jYWw6Ly8vZS8y/L2UyNDFlOGI1MGU4/NTlhNmIwZTQ2MTJm/YWViNzIyOWM0Zjdk/Yzg1ZWIuanBn.jpeg, https://img-c.vavada-cdn.net/rXr9PchOT0_AedwMDASn4xrRCjY_7br_jAc4ogvcJu4/rs:fill/w:464/h:348/bG9jYWw6Ly8vZS8y/L2UyNDFlOGI1MGU4/NTlhNmIwZTQ2MTJm/YWViNzIyOWM0Zjdk/Yzg1ZWIuanBn.jpeg 2x" media="(min-width: 669px)">
            <source srcset="https://img-c.vavada-cdn.net/yzva-jXEnH-kQIsDLn4wNRwHJdHxkqrPxZSZc2Ihs5U/rs:fill/w:216/h:162/bG9jYWw6Ly8vZS8y/L2UyNDFlOGI1MGU4/NTlhNmIwZTQ2MTJm/YWViNzIyOWM0Zjdk/Yzg1ZWIuanBn.jpeg, https://img-c.vavada-cdn.net/lDZG7jqX1x6dDe0GP3wCPAuOuZRXscCymdbOkSwj5SM/rs:fill/w:432/h:324/bG9jYWw6Ly8vZS8y/L2UyNDFlOGI1MGU4/NTlhNmIwZTQ2MTJm/YWViNzIyOWM0Zjdk/Yzg1ZWIuanBn.jpeg 2x">
            <img class="gamecard_img" src="https://img-c.vavada-cdn.net/yVnjfObEM8A6wYZGKrkC4sqITXSu3770V_-3UItWOWc/rs:fill/w:232/h:174/bG9jYWw6Ly8vZS8y/L2UyNDFlOGI1MGU4/NTlhNmIwZTQ2MTJm/YWViNzIyOWM0Zjdk/Yzg1ZWIuanBn.jpeg" loading="lazy"/>
        </picture>
    </div>

    <div class="gamecard_title">
        Sweet Bonanza Super Scatter
    </div>
</div>

    </li>
                        
    <li class="game-catalog_list-item">
        
<div class="gamecard  "
        data-ajax="favorite_gamecard" data-gamecard="show">
    <div class="gamecard_window">
        <ul class="gamecard_flags">
                                                                        <li class="game_flag game_flag_favorite">
                <img src="https://static-c.vavada-cdn.net/img/icons/icon_flags/icon_flag_favorite.1dddb2ef0173b0b647089838e22c25b6.svg"/>
            </li>
        </ul>

        <div class="overlay">
            
            <div class="overlay_background "></div>
            
                        <div class="gamecard_links ">
                                    <a class="gamecard_play btn_approve_small snowplow_link" href="/ru/games/vituss-britva-god-of-random/play">
                        <span>Играть</span>
                    </a>
                                                                    <div class="gamecard_bottom_links">
                                                    <a class="gamecard_demo snowplow_link" href="/ru/games/vituss-britva-god-of-random/demo">
                                <span>Демо</span>
                            </a>
                                                                    </div>
                            </div>
            
        </div>

        <picture>
            <source srcset="https://img-c.vavada-cdn.net/nRY0h7-ptkueawDdvDO-N3G1pvjvj1jKXxv4DUIPSSg/rs:fill/w:220/h:165/bG9jYWw6Ly8vZi9m/L2ZmOWNjNjRmYzQ2/YTYxM2ZiM2RjYzhm/MWNmZjg3MmNkY2Vm/ZTlkNGQucG5n.jpeg, https://img-c.vavada-cdn.net/4iMEjVs9-5l-bYqTNgnypNZh-cDq7ywSehvz4ATtVJs/rs:fill/w:440/h:330/bG9jYWw6Ly8vZi9m/L2ZmOWNjNjRmYzQ2/YTYxM2ZiM2RjYzhm/MWNmZjg3MmNkY2Vm/ZTlkNGQucG5n.jpeg 2x" media="(min-width: 1025px)">
            <source srcset="https://img-c.vavada-cdn.net/4zfGEi93nmVHejgwyYHsQR6D-y5eKkiGxPW5VqQNs6A/rs:fill/w:232/h:174/bG9jYWw6Ly8vZi9m/L2ZmOWNjNjRmYzQ2/YTYxM2ZiM2RjYzhm/MWNmZjg3MmNkY2Vm/ZTlkNGQucG5n.jpeg, https://img-c.vavada-cdn.net/sEiRXjuGaDKI8ftVebEaMYTeQLsH0YXGPV80HRM1PeQ/rs:fill/w:464/h:348/bG9jYWw6Ly8vZi9m/L2ZmOWNjNjRmYzQ2/YTYxM2ZiM2RjYzhm/MWNmZjg3MmNkY2Vm/ZTlkNGQucG5n.jpeg 2x" media="(min-width: 669px)">
            <source srcset="https://img-c.vavada-cdn.net/NRq30VDrFk-CWA5WbnuYKZHunOVJwpVVAEsWTDEMAlI/rs:fill/w:216/h:162/bG9jYWw6Ly8vZi9m/L2ZmOWNjNjRmYzQ2/YTYxM2ZiM2RjYzhm/MWNmZjg3MmNkY2Vm/ZTlkNGQucG5n.jpeg, https://img-c.vavada-cdn.net/AhLgzwrCAsqmLXk5ccJofeSt4O6uY8SD14enmhmdcko/rs:fill/w:432/h:324/bG9jYWw6Ly8vZi9m/L2ZmOWNjNjRmYzQ2/YTYxM2ZiM2RjYzhm/MWNmZjg3MmNkY2Vm/ZTlkNGQucG5n.jpeg 2x">
            <img class="gamecard_img" src="https://img-c.vavada-cdn.net/4zfGEi93nmVHejgwyYHsQR6D-y5eKkiGxPW5VqQNs6A/rs:fill/w:232/h:174/bG9jYWw6Ly8vZi9m/L2ZmOWNjNjRmYzQ2/YTYxM2ZiM2RjYzhm/MWNmZjg3MmNkY2Vm/ZTlkNGQucG5n.jpeg" loading="lazy"/>
        </picture>
    </div>

    <div class="gamecard_title">
        Vituss Britva God of Random
    </div>
</div>

    </li>
                        
    <li class="game-catalog_list-item">
        
<div class="gamecard  "
        data-ajax="favorite_gamecard" data-gamecard="show">
    <div class="gamecard_window">
        <ul class="gamecard_flags">
                                                                        <li class="game_flag game_flag_favorite">
                <img src="https://static-c.vavada-cdn.net/img/icons/icon_flags/icon_flag_favorite.1dddb2ef0173b0b647089838e22c25b6.svg"/>
            </li>
        </ul>

        <div class="overlay">
            
            <div class="overlay_background "></div>
            
                        <div class="gamecard_links ">
                                    <a class="gamecard_play btn_approve_small snowplow_link" href="/ru/games/treasures-of-aztec/play">
                        <span>Играть</span>
                    </a>
                                                                    <div class="gamecard_bottom_links">
                                                    <a class="gamecard_demo snowplow_link" href="/ru/games/treasures-of-aztec/demo">
                                <span>Демо</span>
                            </a>
                                                                    </div>
                            </div>
            
        </div>

        <picture>
            <source srcset="https://img-c.vavada-cdn.net/dSU47k1BfiAEjIyeWsFVFXGO4rkfhl85CIfEUmaHVnA/rs:fill/w:220/h:165/bG9jYWw6Ly8vMy8x/LzMxNjRkYTBhNGM3/OWE3MmI2NDdjZTlj/YTQwYjdlYzcyNTgy/NGNlMzYucG5n.jpeg, https://img-c.vavada-cdn.net/G_5KNRuu6BbagCvuC_b_AeBdN1PlYSPBu7ebj-lbCl8/rs:fill/w:440/h:330/bG9jYWw6Ly8vMy8x/LzMxNjRkYTBhNGM3/OWE3MmI2NDdjZTlj/YTQwYjdlYzcyNTgy/NGNlMzYucG5n.jpeg 2x" media="(min-width: 1025px)">
            <source srcset="https://img-c.vavada-cdn.net/P8pFcx2qeuK35Vn80vW0nr-7OrbV4k19Ut3IfqXTjO0/rs:fill/w:232/h:174/bG9jYWw6Ly8vMy8x/LzMxNjRkYTBhNGM3/OWE3MmI2NDdjZTlj/YTQwYjdlYzcyNTgy/NGNlMzYucG5n.jpeg, https://img-c.vavada-cdn.net/gvetERvDptbocmBEBXi9PotdaQhagatUgRIz9pxvH0I/rs:fill/w:464/h:348/bG9jYWw6Ly8vMy8x/LzMxNjRkYTBhNGM3/OWE3MmI2NDdjZTlj/YTQwYjdlYzcyNTgy/NGNlMzYucG5n.jpeg 2x" media="(min-width: 669px)">
            <source srcset="https://img-c.vavada-cdn.net/XxSwTjJzrT53rbCKi6N4qpaujyCY1GALvBHgnXkWRhw/rs:fill/w:216/h:162/bG9jYWw6Ly8vMy8x/LzMxNjRkYTBhNGM3/OWE3MmI2NDdjZTlj/YTQwYjdlYzcyNTgy/NGNlMzYucG5n.jpeg, https://img-c.vavada-cdn.net/YpvgT1oJRadSIFmh-OyBWOp5szV4kaFZe27lvNNGQP0/rs:fill/w:432/h:324/bG9jYWw6Ly8vMy8x/LzMxNjRkYTBhNGM3/OWE3MmI2NDdjZTlj/YTQwYjdlYzcyNTgy/NGNlMzYucG5n.jpeg 2x">
            <img class="gamecard_img" src="https://img-c.vavada-cdn.net/P8pFcx2qeuK35Vn80vW0nr-7OrbV4k19Ut3IfqXTjO0/rs:fill/w:232/h:174/bG9jYWw6Ly8vMy8x/LzMxNjRkYTBhNGM3/OWE3MmI2NDdjZTlj/YTQwYjdlYzcyNTgy/NGNlMzYucG5n.jpeg" loading="lazy"/>
        </picture>
    </div>

    <div class="gamecard_title">
        Treasures of Aztec
    </div>
</div>

    </li>
                        
    <li class="game-catalog_list-item">
        
<div class="gamecard  "
        data-ajax="favorite_gamecard" data-gamecard="show">
    <div class="gamecard_window">
        <ul class="gamecard_flags">
                                                                        <li class="game_flag game_flag_favorite">
                <img src="https://static-c.vavada-cdn.net/img/icons/icon_flags/icon_flag_favorite.1dddb2ef0173b0b647089838e22c25b6.svg"/>
            </li>
        </ul>

        <div class="overlay">
            
            <div class="overlay_background "></div>
            
                        <div class="gamecard_links ">
                                    <a class="gamecard_play btn_approve_small snowplow_link" href="/ru/games/zeus-vs-hades-gods-of-war/play">
                        <span>Играть</span>
                    </a>
                                                                    <div class="gamecard_bottom_links">
                                                    <a class="gamecard_demo snowplow_link" href="/ru/games/zeus-vs-hades-gods-of-war/demo">
                                <span>Демо</span>
                            </a>
                                                                    </div>
                            </div>
            
        </div>

        <picture>
            <source srcset="https://img-c.vavada-cdn.net/LfdVDJ1oxTj8IXGy1wTkt2mPGcYXBDkqtR1j67gbaTY/rs:fill/w:220/h:165/bG9jYWw6Ly8vMC9j/LzBjOGJiZmJlZjli/N2NiZDZhMzU4NWEx/NWYzMTIzZWE2ODQy/Y2RmZDgucG5n.jpeg, https://img-c.vavada-cdn.net/CLZZBeFtvIVg-_XUbnHM-DfLyYEZZ16HwoXl1FKOlMY/rs:fill/w:440/h:330/bG9jYWw6Ly8vMC9j/LzBjOGJiZmJlZjli/N2NiZDZhMzU4NWEx/NWYzMTIzZWE2ODQy/Y2RmZDgucG5n.jpeg 2x" media="(min-width: 1025px)">
            <source srcset="https://img-c.vavada-cdn.net/9gDlOTD2GfHeUyApI2_sCxnmW62R-p0vyESFD0iKTSM/rs:fill/w:232/h:174/bG9jYWw6Ly8vMC9j/LzBjOGJiZmJlZjli/N2NiZDZhMzU4NWEx/NWYzMTIzZWE2ODQy/Y2RmZDgucG5n.jpeg, https://img-c.vavada-cdn.net/qmR7fHCVik3xpNkJSv1_LN3IyPGKaYAXc3q0YpqAZks/rs:fill/w:464/h:348/bG9jYWw6Ly8vMC9j/LzBjOGJiZmJlZjli/N2NiZDZhMzU4NWEx/NWYzMTIzZWE2ODQy/Y2RmZDgucG5n.jpeg 2x" media="(min-width: 669px)">
            <source srcset="https://img-c.vavada-cdn.net/vGbVRrWECYK-yQ-ezmZQfoIx-RUZ38Zotwt-ASd7iBU/rs:fill/w:216/h:162/bG9jYWw6Ly8vMC9j/LzBjOGJiZmJlZjli/N2NiZDZhMzU4NWEx/NWYzMTIzZWE2ODQy/Y2RmZDgucG5n.jpeg, https://img-c.vavada-cdn.net/UmNSRxxAWlpy5R_WSKDnOKj-K90bxsVS836jtkLE2KA/rs:fill/w:432/h:324/bG9jYWw6Ly8vMC9j/LzBjOGJiZmJlZjli/N2NiZDZhMzU4NWEx/NWYzMTIzZWE2ODQy/Y2RmZDgucG5n.jpeg 2x">
            <img class="gamecard_img" src="https://img-c.vavada-cdn.net/9gDlOTD2GfHeUyApI2_sCxnmW62R-p0vyESFD0iKTSM/rs:fill/w:232/h:174/bG9jYWw6Ly8vMC9j/LzBjOGJiZmJlZjli/N2NiZDZhMzU4NWEx/NWYzMTIzZWE2ODQy/Y2RmZDgucG5n.jpeg" loading="lazy"/>
        </picture>
    </div>

    <div class="gamecard_title">
        Zeus vs Hades - Gods of War
    </div>
</div>

    </li>
                        
    <li class="game-catalog_list-item">
        
<div class="gamecard  "
        data-ajax="favorite_gamecard" data-gamecard="show">
    <div class="gamecard_window">
        <ul class="gamecard_flags">
                                                                        <li class="game_flag game_flag_favorite">
                <img src="https://static-c.vavada-cdn.net/img/icons/icon_flags/icon_flag_favorite.1dddb2ef0173b0b647089838e22c25b6.svg"/>
            </li>
        </ul>

        <div class="overlay">
            
            <div class="overlay_background "></div>
            
                        <div class="gamecard_links ">
                                    <a class="gamecard_play btn_approve_small snowplow_link" href="/ru/games/fury-of-anubis/play">
                        <span>Играть</span>
                    </a>
                                                                    <div class="gamecard_bottom_links">
                                                    <a class="gamecard_demo snowplow_link" href="/ru/games/fury-of-anubis/demo">
                                <span>Демо</span>
                            </a>
                                                                    </div>
                            </div>
            
        </div>

        <picture>
            <source srcset="https://img-c.vavada-cdn.net/ecH1jtOr0AAXYafUQqSy9EO6MhXBmfXqnP-JYATqzGw/rs:fill/w:220/h:165/bG9jYWw6Ly8vOS9j/LzljNzQ5ODdlYzg0/OTFmM2UyNDE2ZjAx/NDAyOWMwMGQ0ZGM3/Y2NiOTgucG5n.jpeg, https://img-c.vavada-cdn.net/B29lkLcqrs2JZlD5s_ddJwfwq6mvQ_i1bqPmD0ZRW0Y/rs:fill/w:440/h:330/bG9jYWw6Ly8vOS9j/LzljNzQ5ODdlYzg0/OTFmM2UyNDE2ZjAx/NDAyOWMwMGQ0ZGM3/Y2NiOTgucG5n.jpeg 2x" media="(min-width: 1025px)">
            <source srcset="https://img-c.vavada-cdn.net/SSt8V9C8jz5DKbIUQU1KCuvzX3mpVongxALBeUpZfPA/rs:fill/w:232/h:174/bG9jYWw6Ly8vOS9j/LzljNzQ5ODdlYzg0/OTFmM2UyNDE2ZjAx/NDAyOWMwMGQ0ZGM3/Y2NiOTgucG5n.jpeg, https://img-c.vavada-cdn.net/RU_9EDWfQ7apHGkrZm9cjq9xKjw65Us5GtQVMpL1cQo/rs:fill/w:464/h:348/bG9jYWw6Ly8vOS9j/LzljNzQ5ODdlYzg0/OTFmM2UyNDE2ZjAx/NDAyOWMwMGQ0ZGM3/Y2NiOTgucG5n.jpeg 2x" media="(min-width: 669px)">
            <source srcset="https://img-c.vavada-cdn.net/DMx6v_MjKXiRS3pCQI7n9Q_l7rJMv5ZmIWBeCi-oxpc/rs:fill/w:216/h:162/bG9jYWw6Ly8vOS9j/LzljNzQ5ODdlYzg0/OTFmM2UyNDE2ZjAx/NDAyOWMwMGQ0ZGM3/Y2NiOTgucG5n.jpeg, https://img-c.vavada-cdn.net/rf6mOs2LOeLPyuRRJ0cVXeOh-0iiJO64hJot1PTNxwg/rs:fill/w:432/h:324/bG9jYWw6Ly8vOS9j/LzljNzQ5ODdlYzg0/OTFmM2UyNDE2ZjAx/NDAyOWMwMGQ0ZGM3/Y2NiOTgucG5n.jpeg 2x">
            <img class="gamecard_img" src="https://img-c.vavada-cdn.net/SSt8V9C8jz5DKbIUQU1KCuvzX3mpVongxALBeUpZfPA/rs:fill/w:232/h:174/bG9jYWw6Ly8vOS9j/LzljNzQ5ODdlYzg0/OTFmM2UyNDE2ZjAx/NDAyOWMwMGQ0ZGM3/Y2NiOTgucG5n.jpeg" loading="lazy"/>
        </picture>
    </div>

    <div class="gamecard_title">
        Fury of Anubis
    </div>
</div>

    </li>
                        
    <li class="game-catalog_list-item">
        
<div class="gamecard  "
        data-ajax="favorite_gamecard" data-gamecard="show">
    <div class="gamecard_window">
        <ul class="gamecard_flags">
                                                                        <li class="game_flag game_flag_favorite">
                <img src="https://static-c.vavada-cdn.net/img/icons/icon_flags/icon_flag_favorite.1dddb2ef0173b0b647089838e22c25b6.svg"/>
            </li>
        </ul>

        <div class="overlay">
            
            <div class="overlay_background "></div>
            
                        <div class="gamecard_links ">
                                    <a class="gamecard_play btn_approve_small snowplow_link" href="/ru/games/minotaurus/play">
                        <span>Играть</span>
                    </a>
                                                                    <div class="gamecard_bottom_links">
                                                    <a class="gamecard_demo snowplow_link" href="/ru/games/minotaurus/demo">
                                <span>Демо</span>
                            </a>
                                                                    </div>
                            </div>
            
        </div>

        <picture>
            <source srcset="https://img-c.vavada-cdn.net/EMdfvDZ8vWhenupjlwChVcswV2FqnkVOXtJTZeJINI4/rs:fill/w:220/h:165/bG9jYWw6Ly8vZC8w/L2QwYTBjMDA3YWJh/ZTNjNWJiNzcxMjhm/ZTIyMDQyMDRmZjJh/NDkzODUuanBn.jpeg, https://img-c.vavada-cdn.net/EtXhyG5t2iQXPUVR3b_yuPfRnRX629bKiiTC7GEIlYQ/rs:fill/w:440/h:330/bG9jYWw6Ly8vZC8w/L2QwYTBjMDA3YWJh/ZTNjNWJiNzcxMjhm/ZTIyMDQyMDRmZjJh/NDkzODUuanBn.jpeg 2x" media="(min-width: 1025px)">
            <source srcset="https://img-c.vavada-cdn.net/YqImuUTAJIvtNIohsJ3nrMZUgswVkXHVnefAdW0ZG70/rs:fill/w:232/h:174/bG9jYWw6Ly8vZC8w/L2QwYTBjMDA3YWJh/ZTNjNWJiNzcxMjhm/ZTIyMDQyMDRmZjJh/NDkzODUuanBn.jpeg, https://img-c.vavada-cdn.net/wZULRBche6XPcLvLaIJiJucKR876rm_RX2CNx1dcOX8/rs:fill/w:464/h:348/bG9jYWw6Ly8vZC8w/L2QwYTBjMDA3YWJh/ZTNjNWJiNzcxMjhm/ZTIyMDQyMDRmZjJh/NDkzODUuanBn.jpeg 2x" media="(min-width: 669px)">
            <source srcset="https://img-c.vavada-cdn.net/6Rwz8NnG4EoPdMwOGvpKdfv7Kt-y2aUc7SvCcSBwUaA/rs:fill/w:216/h:162/bG9jYWw6Ly8vZC8w/L2QwYTBjMDA3YWJh/ZTNjNWJiNzcxMjhm/ZTIyMDQyMDRmZjJh/NDkzODUuanBn.jpeg, https://img-c.vavada-cdn.net/C8IMMLQKkoK87jvjwIQHIegioXk7jCDLC24WkGXry2A/rs:fill/w:432/h:324/bG9jYWw6Ly8vZC8w/L2QwYTBjMDA3YWJh/ZTNjNWJiNzcxMjhm/ZTIyMDQyMDRmZjJh/NDkzODUuanBn.jpeg 2x">
            <img class="gamecard_img" src="https://img-c.vavada-cdn.net/YqImuUTAJIvtNIohsJ3nrMZUgswVkXHVnefAdW0ZG70/rs:fill/w:232/h:174/bG9jYWw6Ly8vZC8w/L2QwYTBjMDA3YWJh/ZTNjNWJiNzcxMjhm/ZTIyMDQyMDRmZjJh/NDkzODUuanBn.jpeg" loading="lazy"/>
        </picture>
    </div>

    <div class="gamecard_title">
        Minotaurus
    </div>
</div>

    </li>
                        
    <li class="game-catalog_list-item">
        
<div class="gamecard  "
        data-ajax="favorite_gamecard" data-gamecard="show">
    <div class="gamecard_window">
        <ul class="gamecard_flags">
                                                                        <li class="game_flag game_flag_favorite">
                <img src="https://static-c.vavada-cdn.net/img/icons/icon_flags/icon_flag_favorite.1dddb2ef0173b0b647089838e22c25b6.svg"/>
            </li>
        </ul>

        <div class="overlay">
            
            <div class="overlay_background "></div>
            
                        <div class="gamecard_links ">
                                    <a class="gamecard_play btn_approve_small snowplow_link" href="/ru/games/book-of-ra-deluxe/play">
                        <span>Играть</span>
                    </a>
                                                                    <div class="gamecard_bottom_links">
                                                    <a class="gamecard_demo snowplow_link" href="/ru/games/book-of-ra-deluxe/demo">
                                <span>Демо</span>
                            </a>
                                                                    </div>
                            </div>
            
        </div>

        <picture>
            <source srcset="https://img-c.vavada-cdn.net/BBbZDah6j3yBkfO0CaSrGw3w8Rbvl95kwrn_cw4Mvo0/rs:fill/w:220/h:165/bG9jYWw6Ly8vMy81/LzM1ZDYwNWIzNDMw/NzNlNWM0NGUxODUz/OTVjNzFhN2E0YWYz/OTZjMTIuanBn.jpeg, https://img-c.vavada-cdn.net/W-yup9oLtilgHYp1dII5HdBhkrVY5p36ubbuqz4S6KU/rs:fill/w:440/h:330/bG9jYWw6Ly8vMy81/LzM1ZDYwNWIzNDMw/NzNlNWM0NGUxODUz/OTVjNzFhN2E0YWYz/OTZjMTIuanBn.jpeg 2x" media="(min-width: 1025px)">
            <source srcset="https://img-c.vavada-cdn.net/houQFQpqzte1b_O55Xr--dl6bfHh-3jyqhfB6A-j2Ig/rs:fill/w:232/h:174/bG9jYWw6Ly8vMy81/LzM1ZDYwNWIzNDMw/NzNlNWM0NGUxODUz/OTVjNzFhN2E0YWYz/OTZjMTIuanBn.jpeg, https://img-c.vavada-cdn.net/J3nLZbizhicDWGfOXMOXG3OtEy1yk-GiTnF5f64jdoE/rs:fill/w:464/h:348/bG9jYWw6Ly8vMy81/LzM1ZDYwNWIzNDMw/NzNlNWM0NGUxODUz/OTVjNzFhN2E0YWYz/OTZjMTIuanBn.jpeg 2x" media="(min-width: 669px)">
            <source srcset="https://img-c.vavada-cdn.net/d9C92oTrY_BFnF-G-UUdzy6JukKgNofPm6juvp8zwrE/rs:fill/w:216/h:162/bG9jYWw6Ly8vMy81/LzM1ZDYwNWIzNDMw/NzNlNWM0NGUxODUz/OTVjNzFhN2E0YWYz/OTZjMTIuanBn.jpeg, https://img-c.vavada-cdn.net/5bfcxMZ6k9UuwBoJ8cNyMTsNhKEWjCjvZHYVLecf1uM/rs:fill/w:432/h:324/bG9jYWw6Ly8vMy81/LzM1ZDYwNWIzNDMw/NzNlNWM0NGUxODUz/OTVjNzFhN2E0YWYz/OTZjMTIuanBn.jpeg 2x">
            <img class="gamecard_img" src="https://img-c.vavada-cdn.net/houQFQpqzte1b_O55Xr--dl6bfHh-3jyqhfB6A-j2Ig/rs:fill/w:232/h:174/bG9jYWw6Ly8vMy81/LzM1ZDYwNWIzNDMw/NzNlNWM0NGUxODUz/OTVjNzFhN2E0YWYz/OTZjMTIuanBn.jpeg" loading="lazy"/>
        </picture>
    </div>

    <div class="gamecard_title">
        Book of Ra Deluxe
    </div>
</div>

    </li>
                        
    <li class="game-catalog_list-item">
        
<div class="gamecard  "
        data-ajax="favorite_gamecard" data-gamecard="show">
    <div class="gamecard_window">
        <ul class="gamecard_flags">
                                                                        <li class="game_flag game_flag_favorite">
                <img src="https://static-c.vavada-cdn.net/img/icons/icon_flags/icon_flag_favorite.1dddb2ef0173b0b647089838e22c25b6.svg"/>
            </li>
        </ul>

        <div class="overlay">
            
            <div class="overlay_background "></div>
            
                        <div class="gamecard_links ">
                                    <a class="gamecard_play btn_approve_small snowplow_link" href="/ru/games/pragmaticexternal-dog-house-megaways/play">
                        <span>Играть</span>
                    </a>
                                                                    <div class="gamecard_bottom_links">
                                                    <a class="gamecard_demo snowplow_link" href="/ru/games/pragmaticexternal-dog-house-megaways/demo">
                                <span>Демо</span>
                            </a>
                                                                    </div>
                            </div>
            
        </div>

        <picture>
            <source srcset="https://img-c.vavada-cdn.net/0VLu_x5nlLQzcIaIrmbaDGfDWTvvf8-KP-2UzwBnHJY/rs:fill/w:220/h:165/bG9jYWw6Ly8vMS8y/LzEyMmQxZGRjNmI3/YTU5NjllNWYwYmM2/YjYzNTVlMzVkZDYw/YzgzZGIucG5n.jpeg, https://img-c.vavada-cdn.net/oNxtemDtnsRAhuCE8rjZW8YIjAruh4GrTPrVVytenD8/rs:fill/w:440/h:330/bG9jYWw6Ly8vMS8y/LzEyMmQxZGRjNmI3/YTU5NjllNWYwYmM2/YjYzNTVlMzVkZDYw/YzgzZGIucG5n.jpeg 2x" media="(min-width: 1025px)">
            <source srcset="https://img-c.vavada-cdn.net/PtYHzqa6bEB1ItpwfBH8yuypuBpKK8jiryFrLOkfqlM/rs:fill/w:232/h:174/bG9jYWw6Ly8vMS8y/LzEyMmQxZGRjNmI3/YTU5NjllNWYwYmM2/YjYzNTVlMzVkZDYw/YzgzZGIucG5n.jpeg, https://img-c.vavada-cdn.net/NPvFgEAf5jn2O-dA35nAHDPxrVuOBk6QLTXe21_03OI/rs:fill/w:464/h:348/bG9jYWw6Ly8vMS8y/LzEyMmQxZGRjNmI3/YTU5NjllNWYwYmM2/YjYzNTVlMzVkZDYw/YzgzZGIucG5n.jpeg 2x" media="(min-width: 669px)">
            <source srcset="https://img-c.vavada-cdn.net/3w3cLeJ-FbW8TZnpDFNNRvc7jplUGR4PmU9QPEfPrYk/rs:fill/w:216/h:162/bG9jYWw6Ly8vMS8y/LzEyMmQxZGRjNmI3/YTU5NjllNWYwYmM2/YjYzNTVlMzVkZDYw/YzgzZGIucG5n.jpeg, https://img-c.vavada-cdn.net/eiNceBNg1Flwk5BJ__I-aVbS0Tzcl3qWYQ6KxvxIDks/rs:fill/w:432/h:324/bG9jYWw6Ly8vMS8y/LzEyMmQxZGRjNmI3/YTU5NjllNWYwYmM2/YjYzNTVlMzVkZDYw/YzgzZGIucG5n.jpeg 2x">
            <img class="gamecard_img" src="https://img-c.vavada-cdn.net/PtYHzqa6bEB1ItpwfBH8yuypuBpKK8jiryFrLOkfqlM/rs:fill/w:232/h:174/bG9jYWw6Ly8vMS8y/LzEyMmQxZGRjNmI3/YTU5NjllNWYwYmM2/YjYzNTVlMzVkZDYw/YzgzZGIucG5n.jpeg" loading="lazy"/>
        </picture>
    </div>

    <div class="gamecard_title">
        The Dog House Megaways
    </div>
</div>

    </li>
                        
    <li class="game-catalog_list-item">
        
<div class="gamecard  "
        data-ajax="favorite_gamecard" data-gamecard="show">
    <div class="gamecard_window">
        <ul class="gamecard_flags">
                                                                        <li class="game_flag game_flag_favorite">
                <img src="https://static-c.vavada-cdn.net/img/icons/icon_flags/icon_flag_favorite.1dddb2ef0173b0b647089838e22c25b6.svg"/>
            </li>
        </ul>

        <div class="overlay">
            
            <div class="overlay_background "></div>
            
                        <div class="gamecard_links ">
                                    <a class="gamecard_play btn_approve_small snowplow_link" href="/ru/games/big-bass-splash-1000/play">
                        <span>Играть</span>
                    </a>
                                                                    <div class="gamecard_bottom_links">
                                                    <a class="gamecard_demo snowplow_link" href="/ru/games/big-bass-splash-1000/demo">
                                <span>Демо</span>
                            </a>
                                                                    </div>
                            </div>
            
        </div>

        <picture>
            <source srcset="https://img-c.vavada-cdn.net/BZBoclETqEXy78ENLZe31P97gPxBdxJOdrXtJmRPfJ8/rs:fill/w:220/h:165/bG9jYWw6Ly8vNy8x/LzcxNjIyN2Q5MmM0/NGIyMmUxODc3ZDg2/OWI0MGI1NmY5MDIy/NTViMWEuanBn.jpeg, https://img-c.vavada-cdn.net/1SdnzbeVzmzSUFooK2XEeWgeYmq0D0VyYD0n01aGyB0/rs:fill/w:440/h:330/bG9jYWw6Ly8vNy8x/LzcxNjIyN2Q5MmM0/NGIyMmUxODc3ZDg2/OWI0MGI1NmY5MDIy/NTViMWEuanBn.jpeg 2x" media="(min-width: 1025px)">
            <source srcset="https://img-c.vavada-cdn.net/Ze3SCPwG7Ezvqg7ymZfV-ZMyclI9Ee6-r_l6lV29DUo/rs:fill/w:232/h:174/bG9jYWw6Ly8vNy8x/LzcxNjIyN2Q5MmM0/NGIyMmUxODc3ZDg2/OWI0MGI1NmY5MDIy/NTViMWEuanBn.jpeg, https://img-c.vavada-cdn.net/au0ZUT6qKqhgwdR4kUJWMhmolKQ2bE0qbmWDGV5jd0I/rs:fill/w:464/h:348/bG9jYWw6Ly8vNy8x/LzcxNjIyN2Q5MmM0/NGIyMmUxODc3ZDg2/OWI0MGI1NmY5MDIy/NTViMWEuanBn.jpeg 2x" media="(min-width: 669px)">
            <source srcset="https://img-c.vavada-cdn.net/cPZw8lOZGcp7-IyQ_HQbZZezWCs1BBjIedI4OMTaJBU/rs:fill/w:216/h:162/bG9jYWw6Ly8vNy8x/LzcxNjIyN2Q5MmM0/NGIyMmUxODc3ZDg2/OWI0MGI1NmY5MDIy/NTViMWEuanBn.jpeg, https://img-c.vavada-cdn.net/D8QgbhAQBtVZujS784byr8S6mI8XwKZw7-WT6HwvkoM/rs:fill/w:432/h:324/bG9jYWw6Ly8vNy8x/LzcxNjIyN2Q5MmM0/NGIyMmUxODc3ZDg2/OWI0MGI1NmY5MDIy/NTViMWEuanBn.jpeg 2x">
            <img class="gamecard_img" src="https://img-c.vavada-cdn.net/Ze3SCPwG7Ezvqg7ymZfV-ZMyclI9Ee6-r_l6lV29DUo/rs:fill/w:232/h:174/bG9jYWw6Ly8vNy8x/LzcxNjIyN2Q5MmM0/NGIyMmUxODc3ZDg2/OWI0MGI1NmY5MDIy/NTViMWEuanBn.jpeg" loading="lazy"/>
        </picture>
    </div>

    <div class="gamecard_title">
        Big Bass Splash 1000
    </div>
</div>

    </li>
                        
    <li class="game-catalog_list-item">
        
<div class="gamecard  "
        data-ajax="favorite_gamecard" data-gamecard="show">
    <div class="gamecard_window">
        <ul class="gamecard_flags">
                                                                        <li class="game_flag game_flag_favorite">
                <img src="https://static-c.vavada-cdn.net/img/icons/icon_flags/icon_flag_favorite.1dddb2ef0173b0b647089838e22c25b6.svg"/>
            </li>
        </ul>

        <div class="overlay">
            
            <div class="overlay_background "></div>
            
                        <div class="gamecard_links ">
                                    <a class="gamecard_play btn_approve_small snowplow_link" href="/ru/games/slime-bonanza/play">
                        <span>Играть</span>
                    </a>
                                                                    <div class="gamecard_bottom_links">
                                                    <a class="gamecard_demo snowplow_link" href="/ru/games/slime-bonanza/demo">
                                <span>Демо</span>
                            </a>
                                                                    </div>
                            </div>
            
        </div>

        <picture>
            <source srcset="https://img-c.vavada-cdn.net/ouFfegICyfXVKa6luIK23qOs6dKhMxWWWIlKy7c433E/rs:fill/w:220/h:165/bG9jYWw6Ly8vNi8z/LzYzZDM2ZTU2ZGMx/MzA2Y2FlOWMxY2Ux/YjM1MWI2MDFkODMy/ZGMyZTAucG5n.jpeg, https://img-c.vavada-cdn.net/3hXvFOaJ5BnwNjAO7qRaMfd-xxWACubOxjJsFFEyess/rs:fill/w:440/h:330/bG9jYWw6Ly8vNi8z/LzYzZDM2ZTU2ZGMx/MzA2Y2FlOWMxY2Ux/YjM1MWI2MDFkODMy/ZGMyZTAucG5n.jpeg 2x" media="(min-width: 1025px)">
            <source srcset="https://img-c.vavada-cdn.net/FTF6dq2KBgjYguqUbzHLJgyKw1B0YtjtC6RHJu2q5Sw/rs:fill/w:232/h:174/bG9jYWw6Ly8vNi8z/LzYzZDM2ZTU2ZGMx/MzA2Y2FlOWMxY2Ux/YjM1MWI2MDFkODMy/ZGMyZTAucG5n.jpeg, https://img-c.vavada-cdn.net/vsjGvQdK7eexigsxLAvInKEO7l7Uu5aJYdF3jU1O9WQ/rs:fill/w:464/h:348/bG9jYWw6Ly8vNi8z/LzYzZDM2ZTU2ZGMx/MzA2Y2FlOWMxY2Ux/YjM1MWI2MDFkODMy/ZGMyZTAucG5n.jpeg 2x" media="(min-width: 669px)">
            <source srcset="https://img-c.vavada-cdn.net/5qQG3wGDMjo7co_9QFcxjcmbPDtfnViLFKioY4J-HKg/rs:fill/w:216/h:162/bG9jYWw6Ly8vNi8z/LzYzZDM2ZTU2ZGMx/MzA2Y2FlOWMxY2Ux/YjM1MWI2MDFkODMy/ZGMyZTAucG5n.jpeg, https://img-c.vavada-cdn.net/5qmC_IawfbCx5xXgfLFDHWOVE5iCzAEkNRp6iTD0prE/rs:fill/w:432/h:324/bG9jYWw6Ly8vNi8z/LzYzZDM2ZTU2ZGMx/MzA2Y2FlOWMxY2Ux/YjM1MWI2MDFkODMy/ZGMyZTAucG5n.jpeg 2x">
            <img class="gamecard_img" src="https://img-c.vavada-cdn.net/FTF6dq2KBgjYguqUbzHLJgyKw1B0YtjtC6RHJu2q5Sw/rs:fill/w:232/h:174/bG9jYWw6Ly8vNi8z/LzYzZDM2ZTU2ZGMx/MzA2Y2FlOWMxY2Ux/YjM1MWI2MDFkODMy/ZGMyZTAucG5n.jpeg" loading="lazy"/>
        </picture>
    </div>

    <div class="gamecard_title">
        Slime Bonanza
    </div>
</div>

    </li>
                        
    <li class="game-catalog_list-item">
        
<div class="gamecard  "
        data-ajax="favorite_gamecard" data-gamecard="show">
    <div class="gamecard_window">
        <ul class="gamecard_flags">
                                                                        <li class="game_flag game_flag_favorite">
                <img src="https://static-c.vavada-cdn.net/img/icons/icon_flags/icon_flag_favorite.1dddb2ef0173b0b647089838e22c25b6.svg"/>
            </li>
        </ul>

        <div class="overlay">
            
            <div class="overlay_background "></div>
            
                        <div class="gamecard_links ">
                                    <a class="gamecard_play btn_approve_small snowplow_link" href="/ru/games/le-prechaun/play">
                        <span>Играть</span>
                    </a>
                                                                    <div class="gamecard_bottom_links">
                                                    <a class="gamecard_demo snowplow_link" href="/ru/games/le-prechaun/demo">
                                <span>Демо</span>
                            </a>
                                                                    </div>
                            </div>
            
        </div>

        <picture>
            <source srcset="https://img-c.vavada-cdn.net/_kLBtbHRyQmJbMaUZ2H75AxeGmNaoPOFQmowXf9lxaA/rs:fill/w:220/h:165/bG9jYWw6Ly8vZC9i/L2RiZWEyODA0Yzcy/NzA1ZTMwODZmMzNk/MWMxYzhmYzBlNjc2/YmI2YTcucG5n.jpeg, https://img-c.vavada-cdn.net/yVuV_7hKnFoliqYlcOvezqF9vYNq5KfJW6BQ1O1RP9E/rs:fill/w:440/h:330/bG9jYWw6Ly8vZC9i/L2RiZWEyODA0Yzcy/NzA1ZTMwODZmMzNk/MWMxYzhmYzBlNjc2/YmI2YTcucG5n.jpeg 2x" media="(min-width: 1025px)">
            <source srcset="https://img-c.vavada-cdn.net/i7BtMw5DM1eHlz8thNotSS0DmCUmH528WUht8FOMTyQ/rs:fill/w:232/h:174/bG9jYWw6Ly8vZC9i/L2RiZWEyODA0Yzcy/NzA1ZTMwODZmMzNk/MWMxYzhmYzBlNjc2/YmI2YTcucG5n.jpeg, https://img-c.vavada-cdn.net/7s1YXzJZ_dBikuEuLQkYxVWxXBE-ruAMT2VFUjJ4u1k/rs:fill/w:464/h:348/bG9jYWw6Ly8vZC9i/L2RiZWEyODA0Yzcy/NzA1ZTMwODZmMzNk/MWMxYzhmYzBlNjc2/YmI2YTcucG5n.jpeg 2x" media="(min-width: 669px)">
            <source srcset="https://img-c.vavada-cdn.net/TlCzLyebTEGVsLZolxpri3eiKXB32C3epO51pe449IU/rs:fill/w:216/h:162/bG9jYWw6Ly8vZC9i/L2RiZWEyODA0Yzcy/NzA1ZTMwODZmMzNk/MWMxYzhmYzBlNjc2/YmI2YTcucG5n.jpeg, https://img-c.vavada-cdn.net/0_6SdD3mcNIN2IRPkDca-IoJOD4klwT4fhhQ5SI3M_w/rs:fill/w:432/h:324/bG9jYWw6Ly8vZC9i/L2RiZWEyODA0Yzcy/NzA1ZTMwODZmMzNk/MWMxYzhmYzBlNjc2/YmI2YTcucG5n.jpeg 2x">
            <img class="gamecard_img" src="https://img-c.vavada-cdn.net/i7BtMw5DM1eHlz8thNotSS0DmCUmH528WUht8FOMTyQ/rs:fill/w:232/h:174/bG9jYWw6Ly8vZC9i/L2RiZWEyODA0Yzcy/NzA1ZTMwODZmMzNk/MWMxYzhmYzBlNjc2/YmI2YTcucG5n.jpeg" loading="lazy"/>
        </picture>
    </div>

    <div class="gamecard_title">
        Le Prechaun
    </div>
</div>

    </li>
                        
    <li class="game-catalog_list-item">
        
<div class="gamecard  "
        data-ajax="favorite_gamecard" data-gamecard="show">
    <div class="gamecard_window">
        <ul class="gamecard_flags">
                                                                        <li class="game_flag game_flag_favorite">
                <img src="https://static-c.vavada-cdn.net/img/icons/icon_flags/icon_flag_favorite.1dddb2ef0173b0b647089838e22c25b6.svg"/>
            </li>
        </ul>

        <div class="overlay">
            
            <div class="overlay_background "></div>
            
                        <div class="gamecard_links ">
                                    <a class="gamecard_play btn_approve_small snowplow_link" href="/ru/games/dr-rock-garage-solo/play">
                        <span>Играть</span>
                    </a>
                                                                    <div class="gamecard_bottom_links">
                                                    <a class="gamecard_demo snowplow_link" href="/ru/games/dr-rock-garage-solo/demo">
                                <span>Демо</span>
                            </a>
                                                                    </div>
                            </div>
            
        </div>

        <picture>
            <source srcset="https://img-c.vavada-cdn.net/sLgi-lxzoEv4d0dxW3Syy9RTbOBmtGTbqfa83lMRj1c/rs:fill/w:220/h:165/bG9jYWw6Ly8vYy8w/L2MwMTdjZDMzMGM2/ODQxMWFlNjYwZDJj/MTk0Yzg2OTY5ZTBh/ZjVkNTMucG5n.jpeg, https://img-c.vavada-cdn.net/WfRjGx5Dxjcl9i0_cjm3GyDccSs-AfEMcv8YKDqb9zY/rs:fill/w:440/h:330/bG9jYWw6Ly8vYy8w/L2MwMTdjZDMzMGM2/ODQxMWFlNjYwZDJj/MTk0Yzg2OTY5ZTBh/ZjVkNTMucG5n.jpeg 2x" media="(min-width: 1025px)">
            <source srcset="https://img-c.vavada-cdn.net/H-FKo9vNH8KCPgCMarQK9G2r2eH9glIOm0StBVI7-1w/rs:fill/w:232/h:174/bG9jYWw6Ly8vYy8w/L2MwMTdjZDMzMGM2/ODQxMWFlNjYwZDJj/MTk0Yzg2OTY5ZTBh/ZjVkNTMucG5n.jpeg, https://img-c.vavada-cdn.net/kBksH6wrxOtW1M87InlzMbVd22oTdrWOsnmj3GVuD_Y/rs:fill/w:464/h:348/bG9jYWw6Ly8vYy8w/L2MwMTdjZDMzMGM2/ODQxMWFlNjYwZDJj/MTk0Yzg2OTY5ZTBh/ZjVkNTMucG5n.jpeg 2x" media="(min-width: 669px)">
            <source srcset="https://img-c.vavada-cdn.net/CQ-LTTLii6B6sP-FlzN-L4Gv-coL2mWyhbswdeT5_Cc/rs:fill/w:216/h:162/bG9jYWw6Ly8vYy8w/L2MwMTdjZDMzMGM2/ODQxMWFlNjYwZDJj/MTk0Yzg2OTY5ZTBh/ZjVkNTMucG5n.jpeg, https://img-c.vavada-cdn.net/xtaQGbruGldnzmJ_rY6OCnLDQUmkNB7aQYSeYHi7Gvo/rs:fill/w:432/h:324/bG9jYWw6Ly8vYy8w/L2MwMTdjZDMzMGM2/ODQxMWFlNjYwZDJj/MTk0Yzg2OTY5ZTBh/ZjVkNTMucG5n.jpeg 2x">
            <img class="gamecard_img" src="https://img-c.vavada-cdn.net/H-FKo9vNH8KCPgCMarQK9G2r2eH9glIOm0StBVI7-1w/rs:fill/w:232/h:174/bG9jYWw6Ly8vYy8w/L2MwMTdjZDMzMGM2/ODQxMWFlNjYwZDJj/MTk0Yzg2OTY5ZTBh/ZjVkNTMucG5n.jpeg" loading="lazy"/>
        </picture>
    </div>

    <div class="gamecard_title">
        Dr.Rock: Garage Solo
    </div>
</div>

    </li>
                        
    <li class="game-catalog_list-item">
        
<div class="gamecard  "
        data-ajax="favorite_gamecard" data-gamecard="show">
    <div class="gamecard_window">
        <ul class="gamecard_flags">
                                                                        <li class="game_flag game_flag_favorite">
                <img src="https://static-c.vavada-cdn.net/img/icons/icon_flags/icon_flag_favorite.1dddb2ef0173b0b647089838e22c25b6.svg"/>
            </li>
        </ul>

        <div class="overlay">
            
            <div class="overlay_background "></div>
            
                        <div class="gamecard_links ">
                                    <a class="gamecard_play btn_approve_small snowplow_link" href="/ru/games/sugar-rush-1000/play">
                        <span>Играть</span>
                    </a>
                                                                    <div class="gamecard_bottom_links">
                                                    <a class="gamecard_demo snowplow_link" href="/ru/games/sugar-rush-1000/demo">
                                <span>Демо</span>
                            </a>
                                                                    </div>
                            </div>
            
        </div>

        <picture>
            <source srcset="https://img-c.vavada-cdn.net/8K7840STjou0gdmAfs5H3QxyzsYzPqME_TVvDtNqQcA/rs:fill/w:220/h:165/bG9jYWw6Ly8vYi9l/L2JlZjJjZGI1OGY3/ZDhmNWU5ODA3Yjlj/MGYxNzNmZjhmYzU0/NWQ2ZDEucG5n.jpeg, https://img-c.vavada-cdn.net/t7-dkqO4vqN4vjmGx-pkXU0e77FGYq_5MFQUA60eWBs/rs:fill/w:440/h:330/bG9jYWw6Ly8vYi9l/L2JlZjJjZGI1OGY3/ZDhmNWU5ODA3Yjlj/MGYxNzNmZjhmYzU0/NWQ2ZDEucG5n.jpeg 2x" media="(min-width: 1025px)">
            <source srcset="https://img-c.vavada-cdn.net/xcgkPp7st8X-6HseluzFis4uSiOWyyibbP3eiqrfqFc/rs:fill/w:232/h:174/bG9jYWw6Ly8vYi9l/L2JlZjJjZGI1OGY3/ZDhmNWU5ODA3Yjlj/MGYxNzNmZjhmYzU0/NWQ2ZDEucG5n.jpeg, https://img-c.vavada-cdn.net/wqfZ-9XJE4puB5WHUfX0GrYCjM5nlWEAU1jgCX8qsY0/rs:fill/w:464/h:348/bG9jYWw6Ly8vYi9l/L2JlZjJjZGI1OGY3/ZDhmNWU5ODA3Yjlj/MGYxNzNmZjhmYzU0/NWQ2ZDEucG5n.jpeg 2x" media="(min-width: 669px)">
            <source srcset="https://img-c.vavada-cdn.net/jbMNNX_fHzdGMeNyY9NSqzCBmbf6uX3sHsiq7tCbsjU/rs:fill/w:216/h:162/bG9jYWw6Ly8vYi9l/L2JlZjJjZGI1OGY3/ZDhmNWU5ODA3Yjlj/MGYxNzNmZjhmYzU0/NWQ2ZDEucG5n.jpeg, https://img-c.vavada-cdn.net/iQ-9VBC2us0M_qlhGW6dibKRGx1dkoIO8ur6E5OgKag/rs:fill/w:432/h:324/bG9jYWw6Ly8vYi9l/L2JlZjJjZGI1OGY3/ZDhmNWU5ODA3Yjlj/MGYxNzNmZjhmYzU0/NWQ2ZDEucG5n.jpeg 2x">
            <img class="gamecard_img" src="https://img-c.vavada-cdn.net/xcgkPp7st8X-6HseluzFis4uSiOWyyibbP3eiqrfqFc/rs:fill/w:232/h:174/bG9jYWw6Ly8vYi9l/L2JlZjJjZGI1OGY3/ZDhmNWU5ODA3Yjlj/MGYxNzNmZjhmYzU0/NWQ2ZDEucG5n.jpeg" loading="lazy"/>
        </picture>
    </div>

    <div class="gamecard_title">
        Sugar Rush 1000
    </div>
</div>

    </li>
                        
    <li class="game-catalog_list-item">
        
<div class="gamecard  "
        data-ajax="favorite_gamecard" data-gamecard="show">
    <div class="gamecard_window">
        <ul class="gamecard_flags">
                                                                        <li class="game_flag game_flag_favorite">
                <img src="https://static-c.vavada-cdn.net/img/icons/icon_flags/icon_flag_favorite.1dddb2ef0173b0b647089838e22c25b6.svg"/>
            </li>
        </ul>

        <div class="overlay">
            
            <div class="overlay_background "></div>
            
                        <div class="gamecard_links ">
                                    <a class="gamecard_play btn_approve_small snowplow_link" href="/ru/games/royal-xmass-2/play">
                        <span>Играть</span>
                    </a>
                                                                    <div class="gamecard_bottom_links">
                                                    <a class="gamecard_demo snowplow_link" href="/ru/games/royal-xmass-2/demo">
                                <span>Демо</span>
                            </a>
                                                                    </div>
                            </div>
            
        </div>

        <picture>
            <source srcset="https://img-c.vavada-cdn.net/zpilN-7ellPuMVA1MYaiFsq9dfLlHCrfjpJEx-_FJ2o/rs:fill/w:220/h:165/bG9jYWw6Ly8vZC83/L2Q3NjgzZDYzYTZh/OTU0OWFiNmEyZTgw/MTExZTNjMjU2MWJm/MzY5YWEucG5n.jpeg, https://img-c.vavada-cdn.net/-cPCdIyeuN-vbUg5TpLROtefc0Olo3zbEecdontpfLQ/rs:fill/w:440/h:330/bG9jYWw6Ly8vZC83/L2Q3NjgzZDYzYTZh/OTU0OWFiNmEyZTgw/MTExZTNjMjU2MWJm/MzY5YWEucG5n.jpeg 2x" media="(min-width: 1025px)">
            <source srcset="https://img-c.vavada-cdn.net/j9Dta214r9Idwh_u9g33C971NYh0R-YiTX73dBQBnSU/rs:fill/w:232/h:174/bG9jYWw6Ly8vZC83/L2Q3NjgzZDYzYTZh/OTU0OWFiNmEyZTgw/MTExZTNjMjU2MWJm/MzY5YWEucG5n.jpeg, https://img-c.vavada-cdn.net/9DO_VdscgCSZ2ofz6YNskVqmOS2Q5mg9MP_G93IgrPQ/rs:fill/w:464/h:348/bG9jYWw6Ly8vZC83/L2Q3NjgzZDYzYTZh/OTU0OWFiNmEyZTgw/MTExZTNjMjU2MWJm/MzY5YWEucG5n.jpeg 2x" media="(min-width: 669px)">
            <source srcset="https://img-c.vavada-cdn.net/01-p3ntwoW1ZpOXtYjj-hA0ODc3_rvdOMs_enyD5Qrs/rs:fill/w:216/h:162/bG9jYWw6Ly8vZC83/L2Q3NjgzZDYzYTZh/OTU0OWFiNmEyZTgw/MTExZTNjMjU2MWJm/MzY5YWEucG5n.jpeg, https://img-c.vavada-cdn.net/W8BJqBnHgp7gekew32fnHATk2FReW7NYtKIQ4yNEQQY/rs:fill/w:432/h:324/bG9jYWw6Ly8vZC83/L2Q3NjgzZDYzYTZh/OTU0OWFiNmEyZTgw/MTExZTNjMjU2MWJm/MzY5YWEucG5n.jpeg 2x">
            <img class="gamecard_img" src="https://img-c.vavada-cdn.net/j9Dta214r9Idwh_u9g33C971NYh0R-YiTX73dBQBnSU/rs:fill/w:232/h:174/bG9jYWw6Ly8vZC83/L2Q3NjgzZDYzYTZh/OTU0OWFiNmEyZTgw/MTExZTNjMjU2MWJm/MzY5YWEucG5n.jpeg" loading="lazy"/>
        </picture>
    </div>

    <div class="gamecard_title">
        Royal Xmass 2
    </div>
</div>

    </li>
                        
    <li class="game-catalog_list-item">
        
<div class="gamecard  "
        data-ajax="favorite_gamecard" data-gamecard="show">
    <div class="gamecard_window">
        <ul class="gamecard_flags">
                                                                        <li class="game_flag game_flag_favorite">
                <img src="https://static-c.vavada-cdn.net/img/icons/icon_flags/icon_flag_favorite.1dddb2ef0173b0b647089838e22c25b6.svg"/>
            </li>
        </ul>

        <div class="overlay">
            
            <div class="overlay_background "></div>
            
                        <div class="gamecard_links ">
                                    <a class="gamecard_play btn_approve_small snowplow_link" href="/ru/games/big-bass-splash/play">
                        <span>Играть</span>
                    </a>
                                                                    <div class="gamecard_bottom_links">
                                                    <a class="gamecard_demo snowplow_link" href="/ru/games/big-bass-splash/demo">
                                <span>Демо</span>
                            </a>
                                                                    </div>
                            </div>
            
        </div>

        <picture>
            <source srcset="https://img-c.vavada-cdn.net/HVpw7E8A-akPWuPTKIoovcK2aRe4vZoXiz7oRWQj3m8/rs:fill/w:220/h:165/bG9jYWw6Ly8vNS9k/LzVkZmI0OGQ4OWNi/YjUyYWZlOWE4MWM2/YWM3NzQ3YTA3YThi/NmY3MzYucG5n.jpeg, https://img-c.vavada-cdn.net/g9VCmhAuPk2rFMhGSInfTWKiPfqp7QihFkTiqJSiKUM/rs:fill/w:440/h:330/bG9jYWw6Ly8vNS9k/LzVkZmI0OGQ4OWNi/YjUyYWZlOWE4MWM2/YWM3NzQ3YTA3YThi/NmY3MzYucG5n.jpeg 2x" media="(min-width: 1025px)">
            <source srcset="https://img-c.vavada-cdn.net/XgSEvJoS0KBIeI_nWBwpHBFiC7TBuvO6brWDNKO5cps/rs:fill/w:232/h:174/bG9jYWw6Ly8vNS9k/LzVkZmI0OGQ4OWNi/YjUyYWZlOWE4MWM2/YWM3NzQ3YTA3YThi/NmY3MzYucG5n.jpeg, https://img-c.vavada-cdn.net/W5VLgpGCgIBv8yd6D_97HXy-hWDyLq9OzbJb-F-LivQ/rs:fill/w:464/h:348/bG9jYWw6Ly8vNS9k/LzVkZmI0OGQ4OWNi/YjUyYWZlOWE4MWM2/YWM3NzQ3YTA3YThi/NmY3MzYucG5n.jpeg 2x" media="(min-width: 669px)">
            <source srcset="https://img-c.vavada-cdn.net/ioBAuRb9Ka_FIURpakakXDrv_7ZRl10MLIRdTWh2KTs/rs:fill/w:216/h:162/bG9jYWw6Ly8vNS9k/LzVkZmI0OGQ4OWNi/YjUyYWZlOWE4MWM2/YWM3NzQ3YTA3YThi/NmY3MzYucG5n.jpeg, https://img-c.vavada-cdn.net/hcDkWtCJjaTGVyhidSnRKIfTujeBmoLBmUIsWQCRHRw/rs:fill/w:432/h:324/bG9jYWw6Ly8vNS9k/LzVkZmI0OGQ4OWNi/YjUyYWZlOWE4MWM2/YWM3NzQ3YTA3YThi/NmY3MzYucG5n.jpeg 2x">
            <img class="gamecard_img" src="https://img-c.vavada-cdn.net/XgSEvJoS0KBIeI_nWBwpHBFiC7TBuvO6brWDNKO5cps/rs:fill/w:232/h:174/bG9jYWw6Ly8vNS9k/LzVkZmI0OGQ4OWNi/YjUyYWZlOWE4MWM2/YWM3NzQ3YTA3YThi/NmY3MzYucG5n.jpeg" loading="lazy"/>
        </picture>
    </div>

    <div class="gamecard_title">
        Big Bass Splash
    </div>
</div>

    </li>
                        
    <li class="game-catalog_list-item">
        
<div class="gamecard  "
        data-ajax="favorite_gamecard" data-gamecard="show">
    <div class="gamecard_window">
        <ul class="gamecard_flags">
                                                                        <li class="game_flag game_flag_favorite">
                <img src="https://static-c.vavada-cdn.net/img/icons/icon_flags/icon_flag_favorite.1dddb2ef0173b0b647089838e22c25b6.svg"/>
            </li>
        </ul>

        <div class="overlay">
            
            <div class="overlay_background "></div>
            
                        <div class="gamecard_links ">
                                    <a class="gamecard_play btn_approve_small snowplow_link" href="/ru/games/sugar-rush-super-scatter/play">
                        <span>Играть</span>
                    </a>
                                                                    <div class="gamecard_bottom_links">
                                                    <a class="gamecard_demo snowplow_link" href="/ru/games/sugar-rush-super-scatter/demo">
                                <span>Демо</span>
                            </a>
                                                                    </div>
                            </div>
            
        </div>

        <picture>
            <source srcset="https://img-c.vavada-cdn.net/m_UhjPGVD3RQZB1aAkcZW2bMoo0eBuoNaeO9F2sYiiI/rs:fill/w:220/h:165/bG9jYWw6Ly8vZC8y/L2QyMzBiMzNkMjE5/OTY1MDhjMzM0MTYw/ZDRiZDhiMGJkODgw/Mzc1MmEucG5n.jpeg, https://img-c.vavada-cdn.net/Gzul7vQNGk-EIsZXEc66l6jtLN_GA9rV32_bpzUqMOM/rs:fill/w:440/h:330/bG9jYWw6Ly8vZC8y/L2QyMzBiMzNkMjE5/OTY1MDhjMzM0MTYw/ZDRiZDhiMGJkODgw/Mzc1MmEucG5n.jpeg 2x" media="(min-width: 1025px)">
            <source srcset="https://img-c.vavada-cdn.net/wU1pFzTCYPGySOQ_pgbwvCHqkC8qHW07tO1BxKX5EXg/rs:fill/w:232/h:174/bG9jYWw6Ly8vZC8y/L2QyMzBiMzNkMjE5/OTY1MDhjMzM0MTYw/ZDRiZDhiMGJkODgw/Mzc1MmEucG5n.jpeg, https://img-c.vavada-cdn.net/MqGToSldGcXDj3H3RZ3TcaFhHj3S80wi8dsETD859g0/rs:fill/w:464/h:348/bG9jYWw6Ly8vZC8y/L2QyMzBiMzNkMjE5/OTY1MDhjMzM0MTYw/ZDRiZDhiMGJkODgw/Mzc1MmEucG5n.jpeg 2x" media="(min-width: 669px)">
            <source srcset="https://img-c.vavada-cdn.net/thHt2itUh1vqD1c-5fRJ7Sbv2n-87VBys18RkDkDo54/rs:fill/w:216/h:162/bG9jYWw6Ly8vZC8y/L2QyMzBiMzNkMjE5/OTY1MDhjMzM0MTYw/ZDRiZDhiMGJkODgw/Mzc1MmEucG5n.jpeg, https://img-c.vavada-cdn.net/QxMX1wZmqOS9UdLWSlMHPsQ8DjeftxBDTzsgSKhlyNc/rs:fill/w:432/h:324/bG9jYWw6Ly8vZC8y/L2QyMzBiMzNkMjE5/OTY1MDhjMzM0MTYw/ZDRiZDhiMGJkODgw/Mzc1MmEucG5n.jpeg 2x">
            <img class="gamecard_img" src="https://img-c.vavada-cdn.net/wU1pFzTCYPGySOQ_pgbwvCHqkC8qHW07tO1BxKX5EXg/rs:fill/w:232/h:174/bG9jYWw6Ly8vZC8y/L2QyMzBiMzNkMjE5/OTY1MDhjMzM0MTYw/ZDRiZDhiMGJkODgw/Mzc1MmEucG5n.jpeg" loading="lazy"/>
        </picture>
    </div>

    <div class="gamecard_title">
        Sugar Rush Super Scatter
    </div>
</div>

    </li>
                        
    <li class="game-catalog_list-item">
        
<div class="gamecard  "
        data-ajax="favorite_gamecard" data-gamecard="show">
    <div class="gamecard_window">
        <ul class="gamecard_flags">
                                                                        <li class="game_flag game_flag_favorite">
                <img src="https://static-c.vavada-cdn.net/img/icons/icon_flags/icon_flag_favorite.1dddb2ef0173b0b647089838e22c25b6.svg"/>
            </li>
        </ul>

        <div class="overlay">
            
            <div class="overlay_background "></div>
            
                        <div class="gamecard_links ">
                                    <a class="gamecard_play btn_approve_small snowplow_link" href="/ru/games/big-bass-football-bonanza/play">
                        <span>Играть</span>
                    </a>
                                                                    <div class="gamecard_bottom_links">
                                                    <a class="gamecard_demo snowplow_link" href="/ru/games/big-bass-football-bonanza/demo">
                                <span>Демо</span>
                            </a>
                                                                    </div>
                            </div>
            
        </div>

        <picture>
            <source srcset="https://img-c.vavada-cdn.net/GusZOwJeJrqrM6N4dgMrgy47j1rYSrzhaeOW2UymzUs/rs:fill/w:220/h:165/bG9jYWw6Ly8vYy9j/L2NjYTg2ZmJjODk4/M2RlZWZlMTI3M2M3/YjdlN2JiOTUyZTUy/ZGU1YjUucG5n.jpeg, https://img-c.vavada-cdn.net/KIrR563MaZ9j-WxvC10shSqthxRAtOweCGtebTp_ev8/rs:fill/w:440/h:330/bG9jYWw6Ly8vYy9j/L2NjYTg2ZmJjODk4/M2RlZWZlMTI3M2M3/YjdlN2JiOTUyZTUy/ZGU1YjUucG5n.jpeg 2x" media="(min-width: 1025px)">
            <source srcset="https://img-c.vavada-cdn.net/QY1v3bbgzX9ktKSuc4a24RE-hq_ge9ZEv26Bahrww1M/rs:fill/w:232/h:174/bG9jYWw6Ly8vYy9j/L2NjYTg2ZmJjODk4/M2RlZWZlMTI3M2M3/YjdlN2JiOTUyZTUy/ZGU1YjUucG5n.jpeg, https://img-c.vavada-cdn.net/RAzB-rIlMMZiBsyBKwaot7xNv_JqNzqqtMiv1Cv3GNY/rs:fill/w:464/h:348/bG9jYWw6Ly8vYy9j/L2NjYTg2ZmJjODk4/M2RlZWZlMTI3M2M3/YjdlN2JiOTUyZTUy/ZGU1YjUucG5n.jpeg 2x" media="(min-width: 669px)">
            <source srcset="https://img-c.vavada-cdn.net/XQr2jN8gV38Gq9V5rjnKTIRGjU6LJBiw1-nOlBqHhOk/rs:fill/w:216/h:162/bG9jYWw6Ly8vYy9j/L2NjYTg2ZmJjODk4/M2RlZWZlMTI3M2M3/YjdlN2JiOTUyZTUy/ZGU1YjUucG5n.jpeg, https://img-c.vavada-cdn.net/_YniUTrylW-UT1Azc1ynBt6skbLRWY8HA8jaWBQ84bs/rs:fill/w:432/h:324/bG9jYWw6Ly8vYy9j/L2NjYTg2ZmJjODk4/M2RlZWZlMTI3M2M3/YjdlN2JiOTUyZTUy/ZGU1YjUucG5n.jpeg 2x">
            <img class="gamecard_img" src="https://img-c.vavada-cdn.net/QY1v3bbgzX9ktKSuc4a24RE-hq_ge9ZEv26Bahrww1M/rs:fill/w:232/h:174/bG9jYWw6Ly8vYy9j/L2NjYTg2ZmJjODk4/M2RlZWZlMTI3M2M3/YjdlN2JiOTUyZTUy/ZGU1YjUucG5n.jpeg" loading="lazy"/>
        </picture>
    </div>

    <div class="gamecard_title">
        Big Bass Football Bonanza
    </div>
</div>

    </li>
                        
    <li class="game-catalog_list-item">
        
<div class="gamecard  "
        data-ajax="favorite_gamecard" data-gamecard="show">
    <div class="gamecard_window">
        <ul class="gamecard_flags">
                                                                        <li class="game_flag game_flag_favorite">
                <img src="https://static-c.vavada-cdn.net/img/icons/icon_flags/icon_flag_favorite.1dddb2ef0173b0b647089838e22c25b6.svg"/>
            </li>
        </ul>

        <div class="overlay">
            
            <div class="overlay_background "></div>
            
                        <div class="gamecard_links ">
                                    <a class="gamecard_play btn_approve_small snowplow_link" href="/ru/games/big-bass-bonanza-1000/play">
                        <span>Играть</span>
                    </a>
                                                                    <div class="gamecard_bottom_links">
                                                    <a class="gamecard_demo snowplow_link" href="/ru/games/big-bass-bonanza-1000/demo">
                                <span>Демо</span>
                            </a>
                                                                    </div>
                            </div>
            
        </div>

        <picture>
            <source srcset="https://img-c.vavada-cdn.net/OKDKWHUr3lS7WFBwRXUTQMNaiQ3ZvD9K2Dl3GsX0snE/rs:fill/w:220/h:165/bG9jYWw6Ly8vYi82/L2I2YTM4M2I2NTI5/NmFhOTIyN2Q0ZGNk/NTE3NjdmMjYxNDE5/MTk5NjguanBn.jpeg, https://img-c.vavada-cdn.net/g0mhxirSlpOOppZGhQ1QlazStzweoXZJT4yLnjoAU_A/rs:fill/w:440/h:330/bG9jYWw6Ly8vYi82/L2I2YTM4M2I2NTI5/NmFhOTIyN2Q0ZGNk/NTE3NjdmMjYxNDE5/MTk5NjguanBn.jpeg 2x" media="(min-width: 1025px)">
            <source srcset="https://img-c.vavada-cdn.net/hw-syD1Xp-jt0gD8g1ltmzkbsOqHgz581k6x9IU4ryE/rs:fill/w:232/h:174/bG9jYWw6Ly8vYi82/L2I2YTM4M2I2NTI5/NmFhOTIyN2Q0ZGNk/NTE3NjdmMjYxNDE5/MTk5NjguanBn.jpeg, https://img-c.vavada-cdn.net/gD9L73G3qe4Hn7wQDqoyrITHMewHLzSHcR5vDE5HOtA/rs:fill/w:464/h:348/bG9jYWw6Ly8vYi82/L2I2YTM4M2I2NTI5/NmFhOTIyN2Q0ZGNk/NTE3NjdmMjYxNDE5/MTk5NjguanBn.jpeg 2x" media="(min-width: 669px)">
            <source srcset="https://img-c.vavada-cdn.net/k5-723ci346QKGcjyk8yR_skbrZhFT14IxwyA4CiW3w/rs:fill/w:216/h:162/bG9jYWw6Ly8vYi82/L2I2YTM4M2I2NTI5/NmFhOTIyN2Q0ZGNk/NTE3NjdmMjYxNDE5/MTk5NjguanBn.jpeg, https://img-c.vavada-cdn.net/_2xf_uzRLIdUPBvZy1c_su7LzF6sYe3IYCbpvlemVK0/rs:fill/w:432/h:324/bG9jYWw6Ly8vYi82/L2I2YTM4M2I2NTI5/NmFhOTIyN2Q0ZGNk/NTE3NjdmMjYxNDE5/MTk5NjguanBn.jpeg 2x">
            <img class="gamecard_img" src="https://img-c.vavada-cdn.net/hw-syD1Xp-jt0gD8g1ltmzkbsOqHgz581k6x9IU4ryE/rs:fill/w:232/h:174/bG9jYWw6Ly8vYi82/L2I2YTM4M2I2NTI5/NmFhOTIyN2Q0ZGNk/NTE3NjdmMjYxNDE5/MTk5NjguanBn.jpeg" loading="lazy"/>
        </picture>
    </div>

    <div class="gamecard_title">
        Big Bass Bonanza 1000
    </div>
</div>

    </li>
                        
    <li class="game-catalog_list-item">
        
<div class="gamecard  "
        data-ajax="favorite_gamecard" data-gamecard="show">
    <div class="gamecard_window">
        <ul class="gamecard_flags">
                                                                        <li class="game_flag game_flag_favorite">
                <img src="https://static-c.vavada-cdn.net/img/icons/icon_flags/icon_flag_favorite.1dddb2ef0173b0b647089838e22c25b6.svg"/>
            </li>
        </ul>

        <div class="overlay">
            
            <div class="overlay_background "></div>
            
                        <div class="gamecard_links ">
                                    <a class="gamecard_play btn_approve_small snowplow_link" href="/ru/games/hell-butcher/play">
                        <span>Играть</span>
                    </a>
                                                                    <div class="gamecard_bottom_links">
                                                    <a class="gamecard_demo snowplow_link" href="/ru/games/hell-butcher/demo">
                                <span>Демо</span>
                            </a>
                                                                    </div>
                            </div>
            
        </div>

        <picture>
            <source srcset="https://img-c.vavada-cdn.net/Bh6Ef8gCQcx3Eycu93Mmx34u5vLy46uwCgdDcBooh3A/rs:fill/w:220/h:165/bG9jYWw6Ly8vMC9l/LzBlMzg0Njg5MTlj/MzM5YzMxMGI2NzZm/ZWVkZmI2ZGRlODI1/ZDAxMDcucG5n.jpeg, https://img-c.vavada-cdn.net/6GjC2xELD-qITc-YP09Vk8NsKeiy0wEpdkRos-4sCX0/rs:fill/w:440/h:330/bG9jYWw6Ly8vMC9l/LzBlMzg0Njg5MTlj/MzM5YzMxMGI2NzZm/ZWVkZmI2ZGRlODI1/ZDAxMDcucG5n.jpeg 2x" media="(min-width: 1025px)">
            <source srcset="https://img-c.vavada-cdn.net/VTv65_WOqE_tF3F_RSWdT3bLVptyZbremdugOJf4JaA/rs:fill/w:232/h:174/bG9jYWw6Ly8vMC9l/LzBlMzg0Njg5MTlj/MzM5YzMxMGI2NzZm/ZWVkZmI2ZGRlODI1/ZDAxMDcucG5n.jpeg, https://img-c.vavada-cdn.net/HSWQNRLumOzRAQLHnWYv1kPWehRMn5lrpo34uuVWcM0/rs:fill/w:464/h:348/bG9jYWw6Ly8vMC9l/LzBlMzg0Njg5MTlj/MzM5YzMxMGI2NzZm/ZWVkZmI2ZGRlODI1/ZDAxMDcucG5n.jpeg 2x" media="(min-width: 669px)">
            <source srcset="https://img-c.vavada-cdn.net/H1sTp54z2dl6ePM69Hw6tm1RgJeXa_QK8f91FgPiFhk/rs:fill/w:216/h:162/bG9jYWw6Ly8vMC9l/LzBlMzg0Njg5MTlj/MzM5YzMxMGI2NzZm/ZWVkZmI2ZGRlODI1/ZDAxMDcucG5n.jpeg, https://img-c.vavada-cdn.net/wAfDogZate3PTgVO7OCxUXjdY61nv0xlYM-QxgR-7Ok/rs:fill/w:432/h:324/bG9jYWw6Ly8vMC9l/LzBlMzg0Njg5MTlj/MzM5YzMxMGI2NzZm/ZWVkZmI2ZGRlODI1/ZDAxMDcucG5n.jpeg 2x">
            <img class="gamecard_img" src="https://img-c.vavada-cdn.net/VTv65_WOqE_tF3F_RSWdT3bLVptyZbremdugOJf4JaA/rs:fill/w:232/h:174/bG9jYWw6Ly8vMC9l/LzBlMzg0Njg5MTlj/MzM5YzMxMGI2NzZm/ZWVkZmI2ZGRlODI1/ZDAxMDcucG5n.jpeg" loading="lazy"/>
        </picture>
    </div>

    <div class="gamecard_title">
        Hell Butcher
    </div>
</div>

    </li>
                        
    <li class="game-catalog_list-item">
        
<div class="gamecard  "
        data-ajax="favorite_gamecard" data-gamecard="show">
    <div class="gamecard_window">
        <ul class="gamecard_flags">
                                                                        <li class="game_flag game_flag_favorite">
                <img src="https://static-c.vavada-cdn.net/img/icons/icon_flags/icon_flag_favorite.1dddb2ef0173b0b647089838e22c25b6.svg"/>
            </li>
        </ul>

        <div class="overlay">
            
            <div class="overlay_background "></div>
            
                        <div class="gamecard_links ">
                                    <a class="gamecard_play btn_approve_small snowplow_link" href="/ru/games/book-of-santa/play">
                        <span>Играть</span>
                    </a>
                                                                    <div class="gamecard_bottom_links">
                                                    <a class="gamecard_demo snowplow_link" href="/ru/games/book-of-santa/demo">
                                <span>Демо</span>
                            </a>
                                                                    </div>
                            </div>
            
        </div>

        <picture>
            <source srcset="https://img-c.vavada-cdn.net/sX5CLkiR6_YXTdSBTUZDLTlQn3MPJf2-CkFzZElyQI0/rs:fill/w:220/h:165/bG9jYWw6Ly8vZS8w/L2UwZDU4MzI1NWUy/Njg3YjMwOTAwYzhm/OTY4NjY1NmE4NzQ4/NjIyMzYuanBn.jpeg, https://img-c.vavada-cdn.net/kA8epsARVux2MP9ALXOaSkx55um-t4Gog5Fe72NuBQk/rs:fill/w:440/h:330/bG9jYWw6Ly8vZS8w/L2UwZDU4MzI1NWUy/Njg3YjMwOTAwYzhm/OTY4NjY1NmE4NzQ4/NjIyMzYuanBn.jpeg 2x" media="(min-width: 1025px)">
            <source srcset="https://img-c.vavada-cdn.net/NXQaxFrOkhYG2G2i4wAdwhbL2kDyqsQbrOa_lDqT-OM/rs:fill/w:232/h:174/bG9jYWw6Ly8vZS8w/L2UwZDU4MzI1NWUy/Njg3YjMwOTAwYzhm/OTY4NjY1NmE4NzQ4/NjIyMzYuanBn.jpeg, https://img-c.vavada-cdn.net/1uQ1Q8TxUd2B9Lee1cG63KJ1IXwtOrh-6Dr0U4NzjbI/rs:fill/w:464/h:348/bG9jYWw6Ly8vZS8w/L2UwZDU4MzI1NWUy/Njg3YjMwOTAwYzhm/OTY4NjY1NmE4NzQ4/NjIyMzYuanBn.jpeg 2x" media="(min-width: 669px)">
            <source srcset="https://img-c.vavada-cdn.net/S12w0YFfDO1xnmDE0We3gWahy5byZvZNB6pA6-wUr4A/rs:fill/w:216/h:162/bG9jYWw6Ly8vZS8w/L2UwZDU4MzI1NWUy/Njg3YjMwOTAwYzhm/OTY4NjY1NmE4NzQ4/NjIyMzYuanBn.jpeg, https://img-c.vavada-cdn.net/rnS1yDufQ7Gzr4sKFvi0_hEMS9OeCAwy1XSZ_MjR3KA/rs:fill/w:432/h:324/bG9jYWw6Ly8vZS8w/L2UwZDU4MzI1NWUy/Njg3YjMwOTAwYzhm/OTY4NjY1NmE4NzQ4/NjIyMzYuanBn.jpeg 2x">
            <img class="gamecard_img" src="https://img-c.vavada-cdn.net/NXQaxFrOkhYG2G2i4wAdwhbL2kDyqsQbrOa_lDqT-OM/rs:fill/w:232/h:174/bG9jYWw6Ly8vZS8w/L2UwZDU4MzI1NWUy/Njg3YjMwOTAwYzhm/OTY4NjY1NmE4NzQ4/NjIyMzYuanBn.jpeg" loading="lazy"/>
        </picture>
    </div>

    <div class="gamecard_title">
        Book of Santa
    </div>
</div>

    </li>
                        
    <li class="game-catalog_list-item">
        
<div class="gamecard  "
        data-ajax="favorite_gamecard" data-gamecard="show">
    <div class="gamecard_window">
        <ul class="gamecard_flags">
                                                                        <li class="game_flag game_flag_favorite">
                <img src="https://static-c.vavada-cdn.net/img/icons/icon_flags/icon_flag_favorite.1dddb2ef0173b0b647089838e22c25b6.svg"/>
            </li>
        </ul>

        <div class="overlay">
            
            <div class="overlay_background "></div>
            
                        <div class="gamecard_links ">
                                    <a class="gamecard_play btn_approve_small snowplow_link" href="/ru/games/shining-crown/play">
                        <span>Играть</span>
                    </a>
                                                            </div>
            
        </div>

        <picture>
            <source srcset="https://img-c.vavada-cdn.net/Z5_oz071bu4dy7CA_udgrqOuGXQNQcaCJAaMzlprCyQ/rs:fill/w:220/h:165/bG9jYWw6Ly8vYy8w/L2MwYmJiYTliMzM2/NjU3Zjc3MTk2MjU5/NWE5OGU0YzM0NzMz/NmIwMTguanBn.jpeg, https://img-c.vavada-cdn.net/lwOVB4j0i857rgSKc28KPP8Bcs8isW4IZrHnka6HCRU/rs:fill/w:440/h:330/bG9jYWw6Ly8vYy8w/L2MwYmJiYTliMzM2/NjU3Zjc3MTk2MjU5/NWE5OGU0YzM0NzMz/NmIwMTguanBn.jpeg 2x" media="(min-width: 1025px)">
            <source srcset="https://img-c.vavada-cdn.net/k8WOG3lImEd0GKO5ikfnA2UK-XnZv_ddfWwRSrTjQi4/rs:fill/w:232/h:174/bG9jYWw6Ly8vYy8w/L2MwYmJiYTliMzM2/NjU3Zjc3MTk2MjU5/NWE5OGU0YzM0NzMz/NmIwMTguanBn.jpeg, https://img-c.vavada-cdn.net/Q0GA8eJ4zj7i3BHL211B1FMez10EVSU9XjdNNb5T_aI/rs:fill/w:464/h:348/bG9jYWw6Ly8vYy8w/L2MwYmJiYTliMzM2/NjU3Zjc3MTk2MjU5/NWE5OGU0YzM0NzMz/NmIwMTguanBn.jpeg 2x" media="(min-width: 669px)">
            <source srcset="https://img-c.vavada-cdn.net/9Bi9-Dqmjh2Sv-6Juj-j5V761o2-SlMIPGPBEmbDBD8/rs:fill/w:216/h:162/bG9jYWw6Ly8vYy8w/L2MwYmJiYTliMzM2/NjU3Zjc3MTk2MjU5/NWE5OGU0YzM0NzMz/NmIwMTguanBn.jpeg, https://img-c.vavada-cdn.net/RsUgqy6Laubnkb-Adr2nJK6Q770PrznacW4Nqynf3tY/rs:fill/w:432/h:324/bG9jYWw6Ly8vYy8w/L2MwYmJiYTliMzM2/NjU3Zjc3MTk2MjU5/NWE5OGU0YzM0NzMz/NmIwMTguanBn.jpeg 2x">
            <img class="gamecard_img" src="https://img-c.vavada-cdn.net/k8WOG3lImEd0GKO5ikfnA2UK-XnZv_ddfWwRSrTjQi4/rs:fill/w:232/h:174/bG9jYWw6Ly8vYy8w/L2MwYmJiYTliMzM2/NjU3Zjc3MTk2MjU5/NWE5OGU0YzM0NzMz/NmIwMTguanBn.jpeg" loading="lazy"/>
        </picture>
    </div>

    <div class="gamecard_title">
        Shining Crown
    </div>
</div>

    </li>
                        
    <li class="game-catalog_list-item">
        
<div class="gamecard  "
        data-ajax="favorite_gamecard" data-gamecard="show">
    <div class="gamecard_window">
        <ul class="gamecard_flags">
                                                                        <li class="game_flag game_flag_favorite">
                <img src="https://static-c.vavada-cdn.net/img/icons/icon_flags/icon_flag_favorite.1dddb2ef0173b0b647089838e22c25b6.svg"/>
            </li>
        </ul>

        <div class="overlay">
            
            <div class="overlay_background "></div>
            
                        <div class="gamecard_links ">
                                    <a class="gamecard_play btn_approve_small snowplow_link" href="/ru/games/sweet-rush-bonanza/play">
                        <span>Играть</span>
                    </a>
                                                                    <div class="gamecard_bottom_links">
                                                    <a class="gamecard_demo snowplow_link" href="/ru/games/sweet-rush-bonanza/demo">
                                <span>Демо</span>
                            </a>
                                                                    </div>
                            </div>
            
        </div>

        <picture>
            <source srcset="https://img-c.vavada-cdn.net/RvLOuV7aqaYL6uqJ7nLH0v0XusJcma8J4_xFKoHswLo/rs:fill/w:220/h:165/bG9jYWw6Ly8vNy8y/LzcyODYzYWQ1YWQ5/ZDI0NGM3ZjFlMjJl/YTIzZDMzNWJiMTY2/ZDgxMGEucG5n.jpeg, https://img-c.vavada-cdn.net/xqEBW9mJifelIL61noCq31fbbMprkWXPcdNKg4kLAaE/rs:fill/w:440/h:330/bG9jYWw6Ly8vNy8y/LzcyODYzYWQ1YWQ5/ZDI0NGM3ZjFlMjJl/YTIzZDMzNWJiMTY2/ZDgxMGEucG5n.jpeg 2x" media="(min-width: 1025px)">
            <source srcset="https://img-c.vavada-cdn.net/A_vSOnOcm24jkmc8on4ksL6l7PWWyQQpbEB2FsDhSa8/rs:fill/w:232/h:174/bG9jYWw6Ly8vNy8y/LzcyODYzYWQ1YWQ5/ZDI0NGM3ZjFlMjJl/YTIzZDMzNWJiMTY2/ZDgxMGEucG5n.jpeg, https://img-c.vavada-cdn.net/VBHJ14MPgzSIOTsqWczPmtiMwJiHebSrcgI9BQmDTfY/rs:fill/w:464/h:348/bG9jYWw6Ly8vNy8y/LzcyODYzYWQ1YWQ5/ZDI0NGM3ZjFlMjJl/YTIzZDMzNWJiMTY2/ZDgxMGEucG5n.jpeg 2x" media="(min-width: 669px)">
            <source srcset="https://img-c.vavada-cdn.net/Qul6MAJ7-Un1PogsjoqzqxawhgLsvm9y4s7_C6q6xjQ/rs:fill/w:216/h:162/bG9jYWw6Ly8vNy8y/LzcyODYzYWQ1YWQ5/ZDI0NGM3ZjFlMjJl/YTIzZDMzNWJiMTY2/ZDgxMGEucG5n.jpeg, https://img-c.vavada-cdn.net/KmPOIbaLpFv-ZkuyB4dbAX_aggPiUW5kQQVTXTl1RDE/rs:fill/w:432/h:324/bG9jYWw6Ly8vNy8y/LzcyODYzYWQ1YWQ5/ZDI0NGM3ZjFlMjJl/YTIzZDMzNWJiMTY2/ZDgxMGEucG5n.jpeg 2x">
            <img class="gamecard_img" src="https://img-c.vavada-cdn.net/A_vSOnOcm24jkmc8on4ksL6l7PWWyQQpbEB2FsDhSa8/rs:fill/w:232/h:174/bG9jYWw6Ly8vNy8y/LzcyODYzYWQ1YWQ5/ZDI0NGM3ZjFlMjJl/YTIzZDMzNWJiMTY2/ZDgxMGEucG5n.jpeg" loading="lazy"/>
        </picture>
    </div>

    <div class="gamecard_title">
        Sweet Rush Bonanza
    </div>
</div>

    </li>


            </ul>
                            <a class="show_more btn_small snowplow_link" href="/ru/?order=hot&amp;page=2" data-show_more="next">Ещё игры</a>
                    </div>
    </div>

                
            
            

        </div>
    </div>

    
                
<footer data-blur="blur">
    <div class="block footer_main footer_inner_container">
        <ul class="footer_help">
                    <li>
                <a href="/ru/contact-us/"  class="snowplow_link ">
                    Написать нам
                </a>
            </li>
                    <li>
                <a href="/ru/terms-and-conditions"  class="snowplow_link ">
                    Правила и условия
                </a>
            </li>
                    <li>
                <a href="/ru/privacy-policy"  class="snowplow_link ">
                    Политика конфиденциальности
                </a>
            </li>
                    <li>
                <a href="/ru/sport-conditions"  class="snowplow_link ">
                    Правила ставок на спорт
                </a>
            </li>
                    <li>
                <a href="https://affiliates.vavadapart.com/en/login"  class="snowplow_link ">
                    Партнёрская программа
                </a>
            </li>
                    <li>
                <a href="/ru/responsible-gaming"  class="snowplow_link ">
                    Ответственная игра
                </a>
            </li>
            </ul>
        <div class="footer_application">
            <a href="https://vavada-ios-app.com" target="_blank" rel="nofollow, noopener, noreferrer" class="btn_application btn_application_ios">
                <span><svg width="25" height="26" viewBox="0 0 25 26" fill="none" xmlns="http://www.w3.org/2000/svg">
<path d="M16.05 7.33559C16.2337 7.33559 16.5467 7.36568 16.9891 7.42585C17.4315 7.48603 17.9157 7.65796 18.4416 7.94165C18.9759 8.21674 19.46 8.67666 19.8941 9.32141C19.869 9.3472 19.748 9.44176 19.531 9.60509C19.3139 9.75983 19.0718 9.99194 18.8047 10.3014C18.5376 10.6023 18.3039 10.9891 18.1035 11.462C17.9032 11.9262 17.803 12.4807 17.803 13.1254C17.803 13.8647 17.9282 14.4923 18.1787 15.0081C18.4374 15.5239 18.7338 15.9408 19.0677 16.2589C19.4099 16.5683 19.7104 16.7962 19.9692 16.9423C20.2363 17.0884 20.3782 17.1658 20.3949 17.1744C20.3866 17.2088 20.2781 17.514 20.0694 18.0899C19.869 18.6659 19.5351 19.3064 19.0677 20.0113C18.6586 20.6216 18.2162 21.1847 17.7404 21.7005C17.2729 22.2163 16.7095 22.4742 16.05 22.4742C15.6076 22.4742 15.2445 22.4097 14.9607 22.2808C14.6768 22.1432 14.3847 22.01 14.0842 21.881C13.7836 21.7435 13.3788 21.6747 12.8696 21.6747C12.3771 21.6747 11.9639 21.7435 11.63 21.881C11.3044 22.0186 10.9914 22.1561 10.6909 22.2937C10.3987 22.4312 10.0523 22.5 9.65159 22.5C9.04221 22.5 8.50797 22.2507 8.04885 21.7521C7.58973 21.2535 7.11809 20.656 6.63393 19.9597C6.07465 19.1344 5.59466 18.1286 5.19397 16.9423C4.80164 15.7474 4.60547 14.5438 4.60547 13.3317C4.60547 12.0336 4.84338 10.9462 5.31919 10.0693C5.795 9.18386 6.40438 8.51762 7.14731 8.0706C7.89859 7.61498 8.67492 7.38717 9.47629 7.38717C9.90202 7.38717 10.3027 7.46024 10.6783 7.60638C11.054 7.74393 11.4046 7.88577 11.7301 8.03191C12.064 8.17806 12.3646 8.25113 12.6317 8.25113C12.8905 8.25113 13.191 8.17376 13.5332 8.01902C13.8755 7.86428 14.2595 7.71384 14.6852 7.5677C15.1109 7.41296 15.5659 7.33559 16.05 7.33559ZM15.3613 5.69794C15.0358 6.10198 14.6268 6.44154 14.1342 6.71663C13.6417 6.98313 13.1743 7.11638 12.7319 7.11638C12.64 7.11638 12.5524 7.10778 12.4689 7.09059C12.4606 7.0648 12.4522 7.01752 12.4439 6.94874C12.4355 6.87997 12.4313 6.8069 12.4313 6.72953C12.4313 6.21373 12.5399 5.71513 12.7569 5.23372C12.9739 4.74371 13.2202 4.33967 13.4957 4.0216C13.8463 3.59177 14.2887 3.23501 14.8229 2.95132C15.3572 2.66763 15.8664 2.51719 16.3505 2.5C16.3756 2.61176 16.3881 2.745 16.3881 2.89974C16.3881 3.41554 16.2921 3.91844 16.1001 4.40845C15.9081 4.88986 15.6619 5.31969 15.3613 5.69794Z" fill="white"/>
</svg>
</span>
                <div class="btn_application_text">
                    <span>Приложение</span>
                    <span class="btn_application_text_os">для iOS</span>
                </div>
            </a>
            <a href="https://pwavavadacom.com/" target="_blank" rel="nofollow, noopener, noreferrer" class="btn_application btn_application_android">
                <span><svg width="25" height="26" viewBox="0 0 25 26" fill="none" xmlns="http://www.w3.org/2000/svg">
<mask id="mask0_9298_6946" style="mask-type:luminance" maskUnits="userSpaceOnUse" x="0" y="5" width="25" height="16">
<path d="M0 5.70801H25V20.2913H0V5.70801Z" fill="white"/>
</mask>
<g mask="url(#mask0_9298_6946)">
<path d="M23.9356 19.2007C23.9283 19.1535 23.9209 19.1068 23.9132 19.0604C23.7142 17.8583 23.3262 16.6953 22.7636 15.6146C22.5156 15.1386 22.2351 14.6803 21.924 14.243C21.5444 13.7095 21.1203 13.2092 20.6562 12.7474C20.0389 12.1322 19.3542 11.5886 18.6151 11.1271C18.6194 11.1195 18.6237 11.112 18.6281 11.1045C18.8602 10.7031 19.0924 10.3017 19.3246 9.9003L20.0055 8.72431C20.1687 8.44285 20.3316 8.16125 20.4943 7.87953C20.5329 7.81264 20.5635 7.74376 20.5863 7.67291C20.6323 7.52922 20.6473 7.37737 20.6302 7.22745C20.613 7.07754 20.5642 6.93299 20.487 6.80342C20.3971 6.65286 20.2711 6.52716 20.1204 6.43775C19.9831 6.35637 19.8293 6.30687 19.6704 6.29289C19.5488 6.28256 19.4264 6.29318 19.3084 6.3243C19.1742 6.35997 19.0483 6.42179 18.938 6.50623C18.8277 6.59067 18.7351 6.69607 18.6655 6.81638C18.5024 7.09798 18.3395 7.37957 18.1768 7.66116L17.4958 8.83715C17.2638 9.23881 17.0312 9.6397 16.7992 10.0413C16.7738 10.0851 16.7484 10.129 16.723 10.1733C16.6877 10.1592 16.6529 10.1452 16.6176 10.1318C15.3382 9.64305 13.9499 9.37574 12.4988 9.37574C12.4592 9.37564 12.4196 9.37584 12.38 9.37635C11.1246 9.38774 9.87953 9.60422 8.69387 10.0173C8.56011 10.064 8.42768 10.1132 8.29656 10.1649C8.27279 10.1238 8.24908 10.0828 8.22541 10.042C7.99324 9.64041 7.76102 9.23901 7.52875 8.83776L6.84777 7.66162C6.68466 7.38015 6.52175 7.09855 6.35905 6.81684C6.25854 6.64306 6.11064 6.50154 5.93268 6.40885C5.75471 6.31617 5.55405 6.27616 5.35419 6.2935C5.19514 6.30696 5.04124 6.3565 4.90417 6.43836C4.66644 6.57972 4.49372 6.8089 4.42322 7.07653C4.35127 7.34803 4.38978 7.63701 4.53032 7.88014L5.01903 8.72492L5.70001 9.90106C5.93203 10.3027 6.16466 10.7036 6.39668 11.1053C6.3982 11.1086 6.40049 11.112 6.40216 11.1153C5.65576 11.58 4.96442 12.1279 4.34141 12.7486C3.87761 13.2106 3.45351 13.7109 3.07361 14.2442C2.76215 14.6813 2.48166 15.1396 2.23419 15.6159C1.6717 16.6965 1.2837 17.8595 1.08461 19.0616C1.04903 19.2766 1.01951 19.4926 0.996094 19.7092H24C23.9816 19.5397 23.9596 19.3705 23.9339 19.2019L23.9356 19.2007Z" fill="white"/>
<path d="M19.0001 16.8282C19.5004 16.4948 19.5731 15.7232 19.1625 15.1047C18.7519 14.4866 18.0137 14.2557 17.5135 14.5893C17.0133 14.9227 16.9407 15.6943 17.3512 16.3128C17.7617 16.9309 18.4999 17.1618 19.0001 16.8282ZM7.66516 16.3146C8.07575 15.6965 8.00291 14.9247 7.50291 14.5911C7.00257 14.2577 6.26433 14.4886 5.8539 15.1069C5.44347 15.7252 5.51598 16.4967 6.01615 16.8303C6.51632 17.1639 7.25456 16.9331 7.66516 16.3146Z" fill="#34A853"/>
</g>
</svg>
</span>
                <div class="btn_application_text">
                    <span>Приложение</span>
                    <span class="btn_application_text_os">для Android</span>
                </div>
            </a>
        </div>
        <div class="footer_social">
            
<ul class="navigation_social">
                        <li>
                                <a class="snowplow_link social_instagram" href="https://www.instagram.com/v.play.club" target="_blank">
                    <img src="https://static-c.vavada-cdn.net/img/icons/icon_social/icon_social_instagram.4096b56b6cb3c40c7a7d64f5e4fd5281.svg" loading="lazy">
                </a>
            </li>
                                <li>
                                <a class="snowplow_link social_telegram" href="https://t.me/v_connecte" target="_blank">
                    <img src="https://static-c.vavada-cdn.net/img/icons/icon_social/icon_social_telegram.dc7f343e693bf9040464c504b4cb0212.svg" loading="lazy">
                </a>
            </li>
                                <li>
                                <a class="snowplow_link social_vkontakte" href="https://vk.com/vavada_vkgroup" target="_blank">
                    <img src="https://static-c.vavada-cdn.net/img/icons/icon_social/icon_social_vkontakte.b52cbe0f5609522bdfb9151eb7087097.svg" loading="lazy">
                </a>
            </li>
                                <li>
                                <a class="snowplow_link social_youtube" href="https://youtube.com/@vavadaofficial" target="_blank">
                    <img src="https://static-c.vavada-cdn.net/img/icons/icon_social/icon_social_youtube.55ca8bb8b9683beaef4d9f03f0801a00.svg" loading="lazy">
                </a>
            </li>
            </ul>

        </div>
    </div>

    <div class="block footer_second">
        <div class="footer_second_container">
            <div class="footer_inner_container footer_copyright_lang_container">
                <span class="footer_lang_mobile">
<div class="choose_lang">
    <div tabindex="0" class="choose_lang_button"> <!--you must add tabindex for properly working CSS droplists-->
        <img src="https://static-c.vavada-cdn.net/img/icons/icon_country_flags/ru.fb35bb6066b28ec4d9e27c509838ea1b.svg" class="flag_lang" alt="Русский" loading="lazy"/>
        <span>Русский</span>
        <img src="https://static-c.vavada-cdn.net/img/icons/icon_dropdown.ec91691febf3c466a1e87290d466148e.svg" class="arrow_down" alt="Arrow down" loading="lazy">
    </div>
    <ul class="choose_lang_list dropdown_list">
                    <li >
                <a class="snowplow_link choose_lang_box" href="/en/">
                    <img  class="flag_lang" src="https://static-c.vavada-cdn.net/img/icons/icon_country_flags/en.02c53f0bf538e75a136d92769fd1b55e.svg" alt="English" loading="lazy">
                    <span>English</span>
                </a>
            </li>
                    <li >
                <a class="snowplow_link choose_lang_box" href="/az/">
                    <img  class="flag_lang" src="https://static-c.vavada-cdn.net/img/icons/icon_country_flags/az.0c367161c41799556a4589bd9c68b3a0.svg" alt="Azərbaycan" loading="lazy">
                    <span>Azərbaycan</span>
                </a>
            </li>
                    <li >
                <a class="snowplow_link choose_lang_box" href="/bg/">
                    <img  class="flag_lang" src="https://static-c.vavada-cdn.net/img/icons/icon_country_flags/bg.d22e08cfbbb0a345fced842ef95d8ae8.svg" alt="Български" loading="lazy">
                    <span>Български</span>
                </a>
            </li>
                    <li >
                <a class="snowplow_link choose_lang_box" href="/de/">
                    <img  class="flag_lang" src="https://static-c.vavada-cdn.net/img/icons/icon_country_flags/de.f6d12bec8b679cd03221a8dbb71602b5.svg" alt="Deutsch" loading="lazy">
                    <span>Deutsch</span>
                </a>
            </li>
                    <li >
                <a class="snowplow_link choose_lang_box" href="/el/">
                    <img  class="flag_lang" src="https://static-c.vavada-cdn.net/img/icons/icon_country_flags/el.5abe276ad8caba0884de1cec5bb9aaeb.svg" alt="Ελληνικά" loading="lazy">
                    <span>Ελληνικά</span>
                </a>
            </li>
                    <li >
                <a class="snowplow_link choose_lang_box" href="/es-mx/">
                    <img  class="flag_lang" src="https://static-c.vavada-cdn.net/img/icons/icon_country_flags/es_MX.957e196769f9ed1e3714a4fcf4db168a.svg" alt="Español" loading="lazy">
                    <span>Español</span>
                </a>
            </li>
                    <li >
                <a class="snowplow_link choose_lang_box" href="/fi/">
                    <img  class="flag_lang" src="https://static-c.vavada-cdn.net/img/icons/icon_country_flags/fi.eb356f185c86200d41050b9dd9cff69a.svg" alt="Suomi" loading="lazy">
                    <span>Suomi</span>
                </a>
            </li>
                    <li >
                <a class="snowplow_link choose_lang_box" href="/fr-ca/">
                    <img  class="flag_lang" src="https://static-c.vavada-cdn.net/img/icons/icon_country_flags/fr_CA.63ca2113dfbb5f0e9bef95bf25b766d3.svg" alt="Français" loading="lazy">
                    <span>Français</span>
                </a>
            </li>
                    <li >
                <a class="snowplow_link choose_lang_box" href="/hi/">
                    <img  class="flag_lang" src="https://static-c.vavada-cdn.net/img/icons/icon_country_flags/hi.115f916f98dde95f66beadb93fb9272f.svg" alt="हिन्दी" loading="lazy">
                    <span>हिन्दी</span>
                </a>
            </li>
                    <li class="choose_lang_mid_odd_item">
                <a class="snowplow_link choose_lang_box" href="/hu/">
                    <img  class="flag_lang" src="https://static-c.vavada-cdn.net/img/icons/icon_country_flags/hu.a533a7c1703bd91a20007c6d12a0b2e2.svg" alt="Magyar" loading="lazy">
                    <span>Magyar</span>
                </a>
            </li>
                    <li >
                <a class="snowplow_link choose_lang_box" href="/it/">
                    <img  class="flag_lang" src="https://static-c.vavada-cdn.net/img/icons/icon_country_flags/it.ce2f8b55f8097622e5d69c673b34dbce.svg" alt="Italiano" loading="lazy">
                    <span>Italiano</span>
                </a>
            </li>
                    <li >
                <a class="snowplow_link choose_lang_box" href="/ja/">
                    <img  class="flag_lang" src="https://static-c.vavada-cdn.net/img/icons/icon_country_flags/ja.806eec36677ec7912802c43fb9f0d6fb.svg" alt="日本語" loading="lazy">
                    <span>日本語</span>
                </a>
            </li>
                    <li >
                <a class="snowplow_link choose_lang_box" href="/kk/">
                    <img  class="flag_lang" src="https://static-c.vavada-cdn.net/img/icons/icon_country_flags/kk.f5706cb1d8bfb458424b34aa17a4c2f7.svg" alt="Қазақша" loading="lazy">
                    <span>Қазақша</span>
                </a>
            </li>
                    <li >
                <a class="snowplow_link choose_lang_box" href="/ko/">
                    <img  class="flag_lang" src="https://static-c.vavada-cdn.net/img/icons/icon_country_flags/ko.16153c1db64917458efaf6c2f3eebdf0.svg" alt="한국어" loading="lazy">
                    <span>한국어</span>
                </a>
            </li>
                    <li >
                <a class="snowplow_link choose_lang_box" href="/pl/">
                    <img  class="flag_lang" src="https://static-c.vavada-cdn.net/img/icons/icon_country_flags/pl.b29e0b6777c7ab526c792cc44704f2aa.svg" alt="Polski" loading="lazy">
                    <span>Polski</span>
                </a>
            </li>
                    <li >
                <a class="snowplow_link choose_lang_box" href="/pt-br/">
                    <img  class="flag_lang" src="https://static-c.vavada-cdn.net/img/icons/icon_country_flags/pt_BR.42ba3e9cab4bbcd3e495c4e2add75c5c.svg" alt="Português" loading="lazy">
                    <span>Português</span>
                </a>
            </li>
                    <li >
                <a class="snowplow_link choose_lang_box" href="/sv/">
                    <img  class="flag_lang" src="https://static-c.vavada-cdn.net/img/icons/icon_country_flags/sv.75e6602d22431c68e522ef7114aa95aa.svg" alt="Svenska" loading="lazy">
                    <span>Svenska</span>
                </a>
            </li>
                    <li >
                <a class="snowplow_link choose_lang_box" href="/tr/">
                    <img  class="flag_lang" src="https://static-c.vavada-cdn.net/img/icons/icon_country_flags/tr.6d91ee0bb831e2b15012132d6c80b143.svg" alt="Türkçe" loading="lazy">
                    <span>Türkçe</span>
                </a>
            </li>
                    <li >
                <a class="snowplow_link choose_lang_box" href="/uk/">
                    <img  class="flag_lang" src="https://static-c.vavada-cdn.net/img/icons/icon_country_flags/uk.37187578904adbd4f8ec20afac3f3544.svg" alt="Українська" loading="lazy">
                    <span>Українська</span>
                </a>
            </li>
                    <li >
                <a class="snowplow_link choose_lang_box" href="/uz/">
                    <img  class="flag_lang" src="https://static-c.vavada-cdn.net/img/icons/icon_country_flags/uz.3e5f1501ecb5d163b8fe258375aa9cfb.svg" alt="Oʻzbekcha" loading="lazy">
                    <span>Oʻzbekcha</span>
                </a>
            </li>
                <li class="choose_lang_box box_first">
            <img class="flag_lang" src="https://static-c.vavada-cdn.net/img/icons/icon_country_flags/ru.fb35bb6066b28ec4d9e27c509838ea1b.svg" alt="Русский" loading="lazy">
            <span>Русский</span>
            <img src="https://static-c.vavada-cdn.net/img/icons/icon_dropdown.ec91691febf3c466a1e87290d466148e.svg" class="arrow_down" alt="Arrow down" loading="lazy">
        </li>
    </ul>

    <div class="lang_native_select">
        <select data-select_redirect>
                            <option value="/en/" >
                    English
                </option>
                            <option value="/az/" >
                    Azərbaycan
                </option>
                            <option value="/bg/" >
                    Български
                </option>
                            <option value="/de/" >
                    Deutsch
                </option>
                            <option value="/el/" >
                    Ελληνικά
                </option>
                            <option value="/es-mx/" >
                    Español
                </option>
                            <option value="/fi/" >
                    Suomi
                </option>
                            <option value="/fr-ca/" >
                    Français
                </option>
                            <option value="/hi/" >
                    हिन्दी
                </option>
                            <option value="/hu/" >
                    Magyar
                </option>
                            <option value="/it/" >
                    Italiano
                </option>
                            <option value="/ja/" >
                    日本語
                </option>
                            <option value="/kk/" >
                    Қазақша
                </option>
                            <option value="/ko/" >
                    한국어
                </option>
                            <option value="/pl/" >
                    Polski
                </option>
                            <option value="/pt-br/" >
                    Português
                </option>
                            <option value="/ru/" selected="selected">
                    Русский
                </option>
                            <option value="/sv/" >
                    Svenska
                </option>
                            <option value="/tr/" >
                    Türkçe
                </option>
                            <option value="/uk/" >
                    Українська
                </option>
                            <option value="/uz/" >
                    Oʻzbekcha
                </option>
                    </select>
    </div>
</div>
</span>

                <div class="copyright_age_warning">
                                        <div class="warning_item copyright_age_warning_item">
                        <img src="https://static-c.vavada-cdn.net/img/icons/icon_18_plus.0bb0c09f3c8be1a6888c233587a38023.svg" class="age_18" alt="18+" loading="lazy"/>
                        <p class="p_warning">
                            Азартные игры призваны развлекать. Помните, что вы рискуете деньгами, когда делаете ставки. Не тратьте больше, чем можете позволить себе проиграть.
                        </p>
                    </div>
                </div>

                <span class="footer_lang_desktop">
<div class="choose_lang">
    <div tabindex="0" class="choose_lang_button"> <!--you must add tabindex for properly working CSS droplists-->
        <img src="https://static-c.vavada-cdn.net/img/icons/icon_country_flags/ru.fb35bb6066b28ec4d9e27c509838ea1b.svg" class="flag_lang" alt="Русский" loading="lazy"/>
        <span>Русский</span>
        <img src="https://static-c.vavada-cdn.net/img/icons/icon_dropdown.ec91691febf3c466a1e87290d466148e.svg" class="arrow_down" alt="Arrow down" loading="lazy">
    </div>
    <ul class="choose_lang_list dropdown_list">
                    <li >
                <a class="snowplow_link choose_lang_box" href="/en/">
                    <img  class="flag_lang" src="https://static-c.vavada-cdn.net/img/icons/icon_country_flags/en.02c53f0bf538e75a136d92769fd1b55e.svg" alt="English" loading="lazy">
                    <span>English</span>
                </a>
            </li>
                    <li >
                <a class="snowplow_link choose_lang_box" href="/az/">
                    <img  class="flag_lang" src="https://static-c.vavada-cdn.net/img/icons/icon_country_flags/az.0c367161c41799556a4589bd9c68b3a0.svg" alt="Azərbaycan" loading="lazy">
                    <span>Azərbaycan</span>
                </a>
            </li>
                    <li >
                <a class="snowplow_link choose_lang_box" href="/bg/">
                    <img  class="flag_lang" src="https://static-c.vavada-cdn.net/img/icons/icon_country_flags/bg.d22e08cfbbb0a345fced842ef95d8ae8.svg" alt="Български" loading="lazy">
                    <span>Български</span>
                </a>
            </li>
                    <li >
                <a class="snowplow_link choose_lang_box" href="/de/">
                    <img  class="flag_lang" src="https://static-c.vavada-cdn.net/img/icons/icon_country_flags/de.f6d12bec8b679cd03221a8dbb71602b5.svg" alt="Deutsch" loading="lazy">
                    <span>Deutsch</span>
                </a>
            </li>
                    <li >
                <a class="snowplow_link choose_lang_box" href="/el/">
                    <img  class="flag_lang" src="https://static-c.vavada-cdn.net/img/icons/icon_country_flags/el.5abe276ad8caba0884de1cec5bb9aaeb.svg" alt="Ελληνικά" loading="lazy">
                    <span>Ελληνικά</span>
                </a>
            </li>
                    <li >
                <a class="snowplow_link choose_lang_box" href="/es-mx/">
                    <img  class="flag_lang" src="https://static-c.vavada-cdn.net/img/icons/icon_country_flags/es_MX.957e196769f9ed1e3714a4fcf4db168a.svg" alt="Español" loading="lazy">
                    <span>Español</span>
                </a>
            </li>
                    <li >
                <a class="snowplow_link choose_lang_box" href="/fi/">
                    <img  class="flag_lang" src="https://static-c.vavada-cdn.net/img/icons/icon_country_flags/fi.eb356f185c86200d41050b9dd9cff69a.svg" alt="Suomi" loading="lazy">
                    <span>Suomi</span>
                </a>
            </li>
                    <li >
                <a class="snowplow_link choose_lang_box" href="/fr-ca/">
                    <img  class="flag_lang" src="https://static-c.vavada-cdn.net/img/icons/icon_country_flags/fr_CA.63ca2113dfbb5f0e9bef95bf25b766d3.svg" alt="Français" loading="lazy">
                    <span>Français</span>
                </a>
            </li>
                    <li >
                <a class="snowplow_link choose_lang_box" href="/hi/">
                    <img  class="flag_lang" src="https://static-c.vavada-cdn.net/img/icons/icon_country_flags/hi.115f916f98dde95f66beadb93fb9272f.svg" alt="हिन्दी" loading="lazy">
                    <span>हिन्दी</span>
                </a>
            </li>
                    <li class="choose_lang_mid_odd_item">
                <a class="snowplow_link choose_lang_box" href="/hu/">
                    <img  class="flag_lang" src="https://static-c.vavada-cdn.net/img/icons/icon_country_flags/hu.a533a7c1703bd91a20007c6d12a0b2e2.svg" alt="Magyar" loading="lazy">
                    <span>Magyar</span>
                </a>
            </li>
                    <li >
                <a class="snowplow_link choose_lang_box" href="/it/">
                    <img  class="flag_lang" src="https://static-c.vavada-cdn.net/img/icons/icon_country_flags/it.ce2f8b55f8097622e5d69c673b34dbce.svg" alt="Italiano" loading="lazy">
                    <span>Italiano</span>
                </a>
            </li>
                    <li >
                <a class="snowplow_link choose_lang_box" href="/ja/">
                    <img  class="flag_lang" src="https://static-c.vavada-cdn.net/img/icons/icon_country_flags/ja.806eec36677ec7912802c43fb9f0d6fb.svg" alt="日本語" loading="lazy">
                    <span>日本語</span>
                </a>
            </li>
                    <li >
                <a class="snowplow_link choose_lang_box" href="/kk/">
                    <img  class="flag_lang" src="https://static-c.vavada-cdn.net/img/icons/icon_country_flags/kk.f5706cb1d8bfb458424b34aa17a4c2f7.svg" alt="Қазақша" loading="lazy">
                    <span>Қазақша</span>
                </a>
            </li>
                    <li >
                <a class="snowplow_link choose_lang_box" href="/ko/">
                    <img  class="flag_lang" src="https://static-c.vavada-cdn.net/img/icons/icon_country_flags/ko.16153c1db64917458efaf6c2f3eebdf0.svg" alt="한국어" loading="lazy">
                    <span>한국어</span>
                </a>
            </li>
                    <li >
                <a class="snowplow_link choose_lang_box" href="/pl/">
                    <img  class="flag_lang" src="https://static-c.vavada-cdn.net/img/icons/icon_country_flags/pl.b29e0b6777c7ab526c792cc44704f2aa.svg" alt="Polski" loading="lazy">
                    <span>Polski</span>
                </a>
            </li>
                    <li >
                <a class="snowplow_link choose_lang_box" href="/pt-br/">
                    <img  class="flag_lang" src="https://static-c.vavada-cdn.net/img/icons/icon_country_flags/pt_BR.42ba3e9cab4bbcd3e495c4e2add75c5c.svg" alt="Português" loading="lazy">
                    <span>Português</span>
                </a>
            </li>
                    <li >
                <a class="snowplow_link choose_lang_box" href="/sv/">
                    <img  class="flag_lang" src="https://static-c.vavada-cdn.net/img/icons/icon_country_flags/sv.75e6602d22431c68e522ef7114aa95aa.svg" alt="Svenska" loading="lazy">
                    <span>Svenska</span>
                </a>
            </li>
                    <li >
                <a class="snowplow_link choose_lang_box" href="/tr/">
                    <img  class="flag_lang" src="https://static-c.vavada-cdn.net/img/icons/icon_country_flags/tr.6d91ee0bb831e2b15012132d6c80b143.svg" alt="Türkçe" loading="lazy">
                    <span>Türkçe</span>
                </a>
            </li>
                    <li >
                <a class="snowplow_link choose_lang_box" href="/uk/">
                    <img  class="flag_lang" src="https://static-c.vavada-cdn.net/img/icons/icon_country_flags/uk.37187578904adbd4f8ec20afac3f3544.svg" alt="Українська" loading="lazy">
                    <span>Українська</span>
                </a>
            </li>
                    <li >
                <a class="snowplow_link choose_lang_box" href="/uz/">
                    <img  class="flag_lang" src="https://static-c.vavada-cdn.net/img/icons/icon_country_flags/uz.3e5f1501ecb5d163b8fe258375aa9cfb.svg" alt="Oʻzbekcha" loading="lazy">
                    <span>Oʻzbekcha</span>
                </a>
            </li>
                <li class="choose_lang_box box_first">
            <img class="flag_lang" src="https://static-c.vavada-cdn.net/img/icons/icon_country_flags/ru.fb35bb6066b28ec4d9e27c509838ea1b.svg" alt="Русский" loading="lazy">
            <span>Русский</span>
            <img src="https://static-c.vavada-cdn.net/img/icons/icon_dropdown.ec91691febf3c466a1e87290d466148e.svg" class="arrow_down" alt="Arrow down" loading="lazy">
        </li>
    </ul>

    <div class="lang_native_select">
        <select data-select_redirect>
                            <option value="/en/" >
                    English
                </option>
                            <option value="/az/" >
                    Azərbaycan
                </option>
                            <option value="/bg/" >
                    Български
                </option>
                            <option value="/de/" >
                    Deutsch
                </option>
                            <option value="/el/" >
                    Ελληνικά
                </option>
                            <option value="/es-mx/" >
                    Español
                </option>
                            <option value="/fi/" >
                    Suomi
                </option>
                            <option value="/fr-ca/" >
                    Français
                </option>
                            <option value="/hi/" >
                    हिन्दी
                </option>
                            <option value="/hu/" >
                    Magyar
                </option>
                            <option value="/it/" >
                    Italiano
                </option>
                            <option value="/ja/" >
                    日本語
                </option>
                            <option value="/kk/" >
                    Қазақша
                </option>
                            <option value="/ko/" >
                    한국어
                </option>
                            <option value="/pl/" >
                    Polski
                </option>
                            <option value="/pt-br/" >
                    Português
                </option>
                            <option value="/ru/" selected="selected">
                    Русский
                </option>
                            <option value="/sv/" >
                    Svenska
                </option>
                            <option value="/tr/" >
                    Türkçe
                </option>
                            <option value="/uk/" >
                    Українська
                </option>
                            <option value="/uz/" >
                    Oʻzbekcha
                </option>
                    </select>
    </div>
</div>
</span>
            </div>
        </div>
    </div>
</footer>

    
    <div class="glass display_none" data-body="glass"></div> <!-- this glass for pop-ups and mobile menu -->

    


            
        
            
            <script>
                            window.__cdnInjectSentryJs && window.__cdnInjectSentryJs(function () {
                window.sentryInit('https\u003A\/\/9189bdbbfd389f7e877ae722d65efd7c\u0040sentry.pm\/3', 'production');
                window.__cdnInjectMainJs && window.__cdnInjectMainJs();
            });
                    </script>
    
                            <script>
            window.addEventListener('load', function () {
                                                
                
                const interval = setInterval(function () {
                    if (window.vavadaCode && window.vavadaCode.SNOWPLOW_INIT) {
                        const experiments = [];
                        const cacheKeys = [];

                        window.vavadaCode.SNOWPLOW_INIT('https://evnts.in', 'null', {
                            appId: 'vavada',
                            linkEventAllowList: ['snowplow_link'],
                            buttonEventAllowList: ['snowplow_button'],
                            formEventAllowList: ['snowplow_form'],
                            visitorId: "91370d27-809d-4473-9f4b-b78114740084",
                            experiments
                        });

                        if (cacheKeys.length > 0) {
                            fetch('/api/experiments/viewed', {
                                method: 'POST',
                                headers: { 'Content-Type': 'application/json', 'X-Requested-With': 'XMLHttpRequest' },
                                body: JSON.stringify(cacheKeys)
                            });
                        }

                        clearInterval(interval);
                    }
                }, 150);
            });
        </script>
    
    
            <script>
        (function () {
            const widgetId = '1CA248akYo9ut3qeVB3Fvp';

            function loadScript(callback) {
                const script = document.createElement('script');
                script.type = 'text/javascript';
                script.async = true;
                script.src = '//widget.vivochat.ai/script/widget/' + widgetId;
                script.onload = callback;

                const sourceScript = document.getElementsByTagName('script')[0];
                sourceScript.parentNode.insertBefore(script, sourceScript);
            }

            function bindVivoChatButton(event) {
                const btnVivoChat = document.querySelectorAll('[data-help="btn_vivo_chat"]');

                if (btnVivoChat.length !== 0) {
                    btnVivoChat.forEach(function (btn) {
                        btn.classList.remove('visibility_hidden');
                        btn.classList.remove('display_none');
                        btn.addEventListener('click', event);
                    });
                }
            }

            function initWidget() {
                
                vivo_api.onWidgetReady(openVivoChatWidget);
                vivo_api.setRegion('ru');
                vivo_api.run();
            }

            function openVivoChatWidget() {
                if (window.vavadaCode && window.vavadaCode.VIVO_INIT) {
                    window.vavadaCode.VIVO_INIT(vivo_api.open);

                    return;
                }

                bindVivoChatButton(vivo_api.open);
            }

            window.addEventListener('load', function () {
                loadScript(initWidget);
            });
        })();
    </script>



    <script type='text/javascript'>
        if ('serviceWorker' in navigator && !window.location.hostname.startsWith('api.') && !window.location.hostname.startsWith('api-')) {
            const swFlags = {
                allowMirrorFallback: true,
                cdnWorkflowEnabled: true,
            };
            const syncSwFlagsTo = function (target) {
                if (!target || typeof target.postMessage !== 'function') {
                    return;
                }

                target.postMessage({
                    type: 'SET_SW_FLAGS',
                    payload: swFlags,
                });
            };

            window.addEventListener('load', function () {
                navigator.serviceWorker.register('/sw.js').then(function () {
                    if (navigator.serviceWorker.controller) {
                        syncSwFlagsTo(navigator.serviceWorker.controller);
                    }

                    navigator.serviceWorker.ready.then(function (registration) {
                        syncSwFlagsTo(registration && registration.active);
                    }).catch(function () {});

                    navigator.serviceWorker.addEventListener('controllerchange', function () {
                        syncSwFlagsTo(navigator.serviceWorker.controller);
                    });
                }).catch(function () {});
            });
        }
    </script>
</body>
</html>