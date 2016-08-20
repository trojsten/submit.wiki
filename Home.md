# Why new submit app?

Aby sme nemali v liahni, v KSP webe, v testovač-front-ende 3 rôzne kódy na komunikáciu s testovačom
- aby sa všade testovalo korektne 
- aby všade boli všetky features

Aby sa dalo do appky lepšie dokóďovať (kompletne zrefaktorovaná)
- submity nezávislé na úlohe, fungujú nezávisle na task systéme
- oddelený content od riešiteľa (Submit) od contentu od opravovateľa (Review)
- pre každú úlohu viacero konfigurovateľných receiverov

Aby sa ľahko dorobili nové features:
- komunikácia s testovačom na iný spôsob, ako scp
- aby sa mohli vybrať špeciálne úlohy von z trojsten-webu a komunikovať so stránkou o submitoch cez API
- aby mohla liaheň posielať informácie trojsten-webu o submitoch
- odovzdávanie po termíne
- delay medzi submitmi
- ...
