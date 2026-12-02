# Edit 1: paste the new module
Find this line:

  const MODULES = [spyModule, jtrModule, detsModule, ghostModule];
  
Paste this block directly above it, as a new module after Ghostduik:

  /* ---------- Module 5: Snelle beveiliging (Huur in-knop op de hoofdpagina) ---------- */
  const huurModule = (() => {
    const PAKKET = '3';                    // 3 = SWAT-team (30 min, $3.000). Pakket 1 = 10 min, 2 = 20 min
    const LABEL = 'Huur in (30 min)';
    const VERVERS_MS = 3 * 60000;          // formulier op de achtergrond verversen (nieuw token, juiste tijd)

    let frEl = null, wrapEl = null, knopEl = null, styleEl = null;
    let tickTimer = null, pollTimer = null, verversTimer = null;
    let eind = 0, offset = 0;              // eind = einde beveiliging (unix s), offset = servertijd - lokale tijd (ms)
    let fase = 'laden';                    // laden | klaar | verstuurd | verversen | fout
    let wil = false, bezig = false, stil = false, vorigeEind = 0;
    let meldTekst = '', meldFout = false, meldTot = 0;

    const pad = n => (n < 10 ? '0' : '') + n;
    const fmt = s => {
      const h = Math.floor(s / 3600), m = Math.floor(s % 3600 / 60), x = s % 60;
      return (h ? h + ':' + pad(m) : m) + ':' + pad(x);
    };
    const resterend = () => Math.max(0, Math.floor(eind - (Date.now() + offset) / 1000));
    const melding = (t, fout, ms) => { meldTekst = t; meldFout = !!fout; meldTot = Date.now() + (ms || 3500); teken(); };

    function teken() {
      if (!knopEl) return;
      let tekst, cls = 'tk-huur-knop';
      if (meldTekst && Date.now() < meldTot) {
        tekst = meldTekst;
        if (meldFout) cls += ' fout';
      } else {
        const r = resterend();
        if (r > 0) { tekst = '🛡️ Beschermd ' + fmt(r); cls += ' actief'; }
        else tekst = '🛡️ ' + LABEL;
      }
      if (knopEl.textContent !== tekst) knopEl.textContent = tekst;
      if (knopEl.className !== cls) knopEl.className = cls;
    }

    /* Leest het einde van de beveiliging uit de verborgen huur-pagina */
    function leesStatus() {
      let d;
      try { d = frEl && frEl.contentDocument; } catch (e) { return false; }
      const wrap = d && d.getElementById('bv-wrap');
      if (!wrap) return false;
      const e = Number(wrap.getAttribute('data-eind')), n = Number(wrap.getAttribute('data-nu'));
      if (!isFinite(e) || !isFinite(n)) return false;
      eind = e;
      offset = n * 1000 - Date.now();
      return true;
    }

    const laadOpnieuw = () => { frEl.src = location.origin + '/huur.php?_=' + Date.now(); };

    function verversen() {
      if (!frEl) return;
      fase = 'verversen';
      laadOpnieuw();
    }

    function opLoad() {
      if (!frEl) return;
      if (fase === 'verstuurd') {          // antwoord op het inhuren: nu een schone pagina laden
        clearInterval(pollTimer);
        verversen();
        return;
      }
      if (fase === 'verversen') {
        const gelezen = leesStatus();
        fase = gelezen ? 'klaar' : 'fout';
        if (stil) { stil = false; return; }
        const ok = gelezen && eind > vorigeEind;
        bezig = false;
        melding(ok ? '✔ Ingehuurd' : '⚠ Niet gelukt', !ok);
        return;
      }
      /* eerste keer laden */
      if (leesStatus()) {
        fase = 'klaar';
        if (wil) { wil = false; huur(); }
      } else {
        fase = 'fout';
        if (wil) { wil = false; melding('⚠ Kon huur.php niet lezen', true); }
      }
    }

    function huur() {
      if (bezig) return;
      if (fase === 'fout') {               // nog eens proberen te laden
        fase = 'laden'; wil = true;
        melding('⏳ Laden…', false, 15000);
        laadOpnieuw();
        return;
      }
      if (fase !== 'klaar') { wil = true; melding('⏳ Laden…', false, 15000); return; }

      let d;
      try { d = frEl.contentDocument; } catch (e) { return; }
      const radio = d && d.querySelector(`input[name="B1"][value="${PAKKET}"]`);
      const form = d && d.getElementById('bv-form');
      const btn = d && d.getElementById('bv-btn');
      if (!radio || !form || !btn || radio.disabled || btn.disabled) {
        melding('⚠ Nu niet mogelijk', true);
        return;
      }

      bezig = true;
      vorigeEind = eind;
      fase = 'verstuurd';
      radio.click();
      try { form.requestSubmit(btn); } catch (e) { btn.click(); }

      /* Gaat de pagina niet opnieuw laden (AJAX), dan zelf na afloop verversen */
      const doc0 = d;
      let n = 0;
      clearInterval(pollTimer);
      pollTimer = setInterval(() => {
        n++;
        if (fase !== 'verstuurd') { clearInterval(pollTimer); return; }
        let d2 = null;
        try { d2 = frEl && frEl.contentDocument; } catch (e) {}
        const w = d2 && d2.getElementById('bv-wrap');
        if ((d2 === doc0 && w && w.classList.contains('is-actief')) || n >= 20) {
          clearInterval(pollTimer);
          verversen();
        }
      }, 250);
    }

    return {
      id: 'huur',
      name: 'Snelle beveiliging',
      desc: 'Huur-in-knop (30 min) bovenaan de rechter zijbalk',
      default: true,
      start() {
        if (!document.querySelector('.layout-container')) return;   // alleen op de hoofdpagina

        styleEl = document.createElement('style');
        styleEl.textContent = `
          .tk-huur-wrap { position:sticky; top:0; z-index:5; padding:6px; background:#202d31; border-bottom:1px solid #000; }
          .tk-huur-wrap.los { position:fixed; top:8px; right:8px; padding:0; background:none; border:0; z-index:2147483000; }
          .tk-huur-wrap.los .tk-huur-knop { width:auto; min-width:170px; }
          .tk-huur-knop { display:block; width:100%; box-sizing:border-box; padding:8px 6px; border:1px solid #0f0; border-radius:6px;
            background:#0a0; color:#fff; font:bold 13px Verdana,sans-serif; text-align:center; cursor:pointer; }
          .tk-huur-knop:hover { filter:brightness(1.15); }
          .tk-huur-knop.actief { background:#1b5e20; border-color:#3ddc4b; }
          .tk-huur-knop.fout { background:#900; border-color:#f55; }
        `;
        document.head.appendChild(styleEl);

        wrapEl = document.createElement('div');
        wrapEl.className = 'tk-huur-wrap';
        knopEl = document.createElement('button');
        knopEl.type = 'button';
        knopEl.className = 'tk-huur-knop';
        knopEl.addEventListener('click', huur);
        wrapEl.appendChild(knopEl);

        const host = document.querySelector('.sidebar:last-child .sidebar-content');
        if (host) host.insertBefore(wrapEl, host.firstChild);
        else { wrapEl.classList.add('los'); document.body.appendChild(wrapEl); }

        frEl = document.createElement('iframe');
        frEl.setAttribute('data-huur', '1');
        frEl.style.cssText = 'position:fixed;left:-9999px;top:0;width:1000px;height:900px;border:0;visibility:hidden;';
        frEl.addEventListener('load', opLoad);
        frEl.src = location.origin + '/huur.php';
        document.body.appendChild(frEl);

        teken();
        tickTimer = setInterval(teken, 250);
        verversTimer = setInterval(() => {
          if (fase === 'klaar' && !bezig) { stil = true; verversen(); }
        }, VERVERS_MS);
      },
      stop() {
        clearInterval(tickTimer); clearInterval(pollTimer); clearInterval(verversTimer);
        tickTimer = pollTimer = verversTimer = null;
        if (wrapEl) { wrapEl.remove(); wrapEl = null; }
        if (frEl) { frEl.remove(); frEl = null; }
        if (styleEl) { styleEl.remove(); styleEl = null; }
        knopEl = null;
        fase = 'laden'; wil = false; bezig = false; stil = false; eind = 0;
      }
    };
  })();
  
# Edit 2: register the module
Replace the MODULES line with:
javascript
  const MODULES = [spyModule, jtrModule, detsModule, ghostModule, huurModule];

# Edit 3: new setting
Find this line:

    const VERVERS_MS = 3 * 60000;          // formulier op de achtergrond verversen (nieuw token, juiste tijd)
    
Add this line directly below it:

    const TERUG_BIJ_SECONDEN = 60;         // knop verborgen zolang er méér dan dit aantal seconden beveiliging over is (30 min hure - 29 min = 60 s)

# Edit 2: replace the teken() function
Find the whole function, from function teken() { down to its closing brace:

    function teken() {
      if (!knopEl) return;
      let tekst, cls = 'tk-huur-knop';
      if (meldTekst && Date.now() < meldTot) {
        tekst = meldTekst;
        if (meldFout) cls += ' fout';
      } else {
        const r = resterend();
        if (r > 0) { tekst = '🛡️ Beschermd ' + fmt(r); cls += ' actief'; }
        else tekst = '🛡️ ' + LABEL;
      }
      if (knopEl.textContent !== tekst) knopEl.textContent = tekst;
      if (knopEl.className !== cls) knopEl.className = cls;
    }
    
Replace it with:

    function teken() {
      if (!knopEl) return;
      const r = resterend();
      const meldActief = meldTekst && Date.now() < meldTot;

      /* Knop verbergen zolang de beveiliging nog lang genoeg loopt (de bevestiging blijft eerst even zichtbaar) */
      const verberg = !meldActief && r > TERUG_BIJ_SECONDEN;
      if (wrapEl) wrapEl.style.display = verberg ? 'none' : '';
      if (verberg) return;

      let tekst, cls = 'tk-huur-knop';
      if (meldActief) {
        tekst = meldTekst;
        if (meldFout) cls += ' fout';
      } else if (r > 0) {
        tekst = '🛡️ Beschermd ' + fmt(r);
        cls += ' actief';
      } else {
        tekst = '🛡️ ' + LABEL;
      }
      if (knopEl.textContent !== tekst) knopEl.textContent = tekst;
      if (knopEl.className !== cls) knopEl.className = cls;
    }



