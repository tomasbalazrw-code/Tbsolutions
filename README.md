# T.B.Solutions – offline fakturácia

Samostatná offline PWA verzia fakturačnej aplikácie. Nepripája sa na Supabase ani na CNC AI Technolog.

## Nasadenie na GitHub Pages
1. V repozitári otvorte **Settings → Pages**.
2. V časti **Build and deployment** zvoľte **Deploy from a branch**.
3. Vyberte vetvu **main** a priečinok **/(root)**, potom **Save**.
4. Po nasadení otvorte HTTPS adresu. Prvé otvorenie vyžaduje internet; aplikácia si uloží svoj shell do cache.
5. Na iPhone v Safari použite **Zdieľať → Pridať na plochu**. Na Macu ju možno nainštalovať z podporovaného prehliadača.

## Dáta
Dáta sa ukladajú lokálne v IndexedDB konkrétneho prehliadača/zariadenia. V Nastaveniach exportujte JSON zálohu a preneste ju na druhé zariadenie; tam ju importujte. Automatická synchronizácia medzi zariadeniami nie je súčasťou offline verzie.

## Dôležité
Údaje z online aplikácie sa automaticky neprenesú. Pred ostrým používaním overte firemné údaje; historické podklady obsahovali rozdielne DIČ.
