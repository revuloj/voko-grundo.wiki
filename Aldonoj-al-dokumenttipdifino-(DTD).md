Aldonoj al dokumenttipdifino estas iom tiklaj, resp. antaŭ uzi novajn liternomojn (`dtd/vokosgn.dtd`) aŭ amllongigoj (`dtd/vokomll.dtd`) ili devas esti konataj en multaj lokoj, kie legiĝas kaj kontroliĝas la artikoloj. Aliokaze okazas eraroj. Jen la lokoj, kie DTD kaj XML-unuoj momente devas esti aktiualigataj:

1. voko-grundo/dtd/voko*.dtd
2. kopio en [Subversion](https://sourceforge.net/p/retavortaro/code/HEAD/tree/trunk/dtd/) - momente la retpoŝta radaktoservo kaj la Prologa redaktilo ankoraŭ baziĝas sur ĝi
3. Refaru la procezujon `voko-afido` en Github puŝante al ties arĥivo - la Github-agoj en `revo-fonto/.github` uzas sian kopion de DTD por kontroli la sintakson de submetoj
4. Refaru la procezujon `voko-formiko` en Github puŝante al ties arĥivo, kiu uzas DTD por transformi XML al la retpaĝoj
5. Adaptu IMAGE_TAG en la agoj de `revo-fonto/.github` de `stabila` al `latest`por ekuzi la novan procezujon voko-formiko (post kiam ĉio regule funkcias, ŝovu la markon `stabila` al HEAD kaj reŝanĝu IMAGE_TAG en la ago-skriptoj).
6. Faru novajn kodilojn-malkodilojn por la redaktiloj:
  - en `voko-grundo` per `npm run build:codec && npm run build:js`. Tio kreas novan `voko_entities.js` kaj `revo-{eldono}-min.js`, kiun vi kopiu al la servilo (post testado) sub `revo/jsc/`
  - per tiu paŝo ankaŭ kreiĝas `voko_entities.pm`, kiun necesas kopii al `voko-araneo/cgi/perllib/revo` resp. sur la servilon: `files/perllib/revo/voko_entities.pm` (ĝi estas uzata de `cgi/vokosubmx.pl` por akcepti kaj enkodigi redaktojn)
  - en voko-cetonio: `swipl -g dtd2pl_entities loaddtd.pl` - tio kreas voko_entities.pl, kion necesas kopii kaj aktualigi en Subversion, kaj de tie en la redaktiloj testa kaj ĉefa ĉe revaj.steloj.de
7. Refaru la procezujon `voko-akrido` en Github puŝante al ties arĥivo, kiu uzas DTD por transformi XML al simpla HTML por analizi la artikolojn de Revo.