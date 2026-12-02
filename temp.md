# Edit 1: permissions (script header)
Find this line:

// @grant        window.close

Replace it with:

// @grant        window.close
// @grant        GM_xmlhttpRequest
// @connect      discord.com
// @connect      discordapp.com

Tampermonkey will ask you to approve the connection to Discord the first time.

# Edit 2: easy-to-find settings (top of the script)
Find these lines:
  'use strict';

  const SETTINGS_KEY = 'toolkitSettings';
  
Replace them with:
javascript
  'use strict';

  /* =====================================================
     DISCORD-MELDING (Jack The Ripper) - HIER AANPASSEN
     ===================================================== */
  const DISCORD_WEBHOOK = 'PLAK_HIER_JE_WEBHOOK_URL';
  const MELDING_MIN_CONTANT = 5000000000;   // 5.000.000.000 - drempel voor contant geld
  const MELDING_BIJ_SECONDEN = 30;          // melding zodra de countdown op dit aantal seconden staat
  const MELDING_NEGEER_VANAF = 3;           // spelers met zoveel countdowns (of meer) worden genegeerd
  const MELDING_ALLEEN_LAATSTE = false;     // true = alleen melden bij de laatste countdown van een speler
  const MELDING_VALID = '22f3cb38';         // reserve voor de aanvalslink (normaal wordt de link uit de lijst gehaald)

  const SETTINGS_KEY = 'toolkitSettings';
  
# Edit 3: the alert code (inside the Jack The Ripper module)
Find function scan() { (it appears once, in Jack The Ripper) and paste this block directly above it:

    /* ---------- Discord-melding ---------- */
    function stuurDiscord(tekst, claimKey) {
      GM_xmlhttpRequest({
        method: 'POST',
        url: DISCORD_WEBHOOK,
        headers: { 'Content-Type': 'application/json' },
        data: JSON.stringify({ content: tekst, allowed_mentions: { parse: [] } }),
        onerror: () => GM_deleteValue(claimKey),     // netwerkfout: volgende scan opnieuw proberen
        ontimeout: () => GM_deleteValue(claimKey),
        onload: r => { if (r.status === 429) GM_deleteValue(claimKey); }   // rate limit: opnieuw proberen
      });
    }

    function controleerMelding(tr, naam, cash, cashTd, tm, now) {
      if (!DISCORD_WEBHOOK || DISCORD_WEBHOOK.startsWith('PLAK_HIER')) return;
      if (cash <= MELDING_MIN_CONTANT) return;

      const ends = endsVan(tm);
      if (!ends.length || ends.length >= MELDING_NEGEER_VANAF) return;
      const kandidaten = MELDING_ALLEEN_LAATSTE ? [Math.max(...ends)] : ends;

      kandidaten.forEach(e => {
        const rest = Math.ceil((e - now) / 1000);
        if (rest > MELDING_BIJ_SECONDEN || rest <= 0) return;

        /* Eén melding per countdown, gedeeld tussen alle tabbladen */
        const id = naam.toLowerCase() + '|' + e;
        const claim = 'jtrA:' + id;
        if (GM_getValue(claim, 0)) return;
        GM_setValue(claim, now);

        /* Oude meldingsmarkeringen opruimen (> 20 min) */
        const ix = GM_getValue('jtrAIdx', {}) || {};
        ix[id] = now;
        for (const k in ix) {
          if (now - ix[k] > 20 * 60000) { GM_deleteValue('jtrA:' + k); delete ix[k]; }
        }
        GM_setValue('jtrAIdx', ix);

        const c = cashTd.cloneNode(true);
        c.querySelectorAll('.jtr-timer').forEach(x => x.remove());
        const cashTxt = c.textContent.trim();
        const powerTxt = tr.children[3] ? tr.children[3].textContent.trim() : '?';
        const atk = tr.querySelector('a.attack-button');
        const link = atk ? atk.href
          : `${location.origin}/attack.php?x=${encodeURIComponent(naam)}&valid=${MELDING_VALID}`;

        stuurDiscord(
          `${naam} heeft nog ${MELDING_BIJ_SECONDEN} seconden beveiliging! Contant: ${cashTxt} Power: ${powerTxt} ${link}`,
          claim
        );
      });
    }
    
# Edit 4: call it from scan()
Find these two lines:

        let span = cashTd.querySelector('.jtr-timer');
        if (!tm) { if (span) span.remove(); return; }
        
Replace them with:
        let span = cashTd.querySelector('.jtr-timer');
        if (!tm) { if (span) span.remove(); return; }

        controleerMelding(tr, naam, cash, cashTd, tm, now);
        
Then
- Replace PLAK_HIER_JE_WEBHOOK_URL in Edit 2 with your webhook URL, keeping the quotes. 
Change the threshold on the MELDING_MIN_CONTANT line.
- Save the script and reload the game page.

# How it behaves
Message: the text matches your format, for example Naam heeft nog 30 seconden beveiliging! Contant: $5.123.456.789 Power: 1.234.567 <attack link>. I take the attack link from the Attack button in that row, so the valid= code stays correct if it ever changes. I only read the link and don't click anything. If a row has no button, it uses the code from MELDING_VALID.
- One message per countdown: a countdown sends once when it is at 30 seconds or less and the player's cash is above the threshold. 
The sent mark is stored in Tampermonkey, so page refreshes and several open tabs don't cause repeats.
- Three countdowns: players with 3 or more countdowns are ignored.
- Two countdowns: I read your rule literally, so a player with 2 countdowns gets a message when each one reaches 30 seconds,
even if the other is still running. If you only want a message when the last countdown is about to end, set MELDING_ALLEEN_LAATSTE to true.
- Late detection: if you open the list when a countdown already has less than 30 seconds left, it sends right then,
 because it never saw the 30-second mark.
- Rate limit: Discord allows about 30 messages per minute per webhook. If it refuses a message,
the script tries again on the next scan.
- Cash and list: cash comes from the player list, so a player is only checked while they are on a page that
is open and refreshing. Two tabs opening the same message at the exact same moment could very rarely produce a double message.
The worst case is a duplicate, not a lost message.

# To test it
Temporarily set MELDING_MIN_CONTANT to 0.
Add a manual countdown for a visible player that ends in about 40 seconds.
Check that one message appears in Discord at the 30-second mark and that it does not repeat.
Set the threshold back to 5000000000.
