Aldonoj al dokumenttipdifino estas iom tiklaj, resp. antaŭ uzi novajn liternomojn (`dtd/vokosgn.dtd`) aŭ mallongigoj (`dtd/vokomll.dtd`) ili devas esti konataj en multaj lokoj, kie legiĝas kaj kontroliĝas la artikoloj. Aliokaze okazas eraroj. Jen la lokoj, kie DTD kaj XML-unuoj momente devas esti aktiualigataj:

1. Kreu novan eldonon de voko-grundo kaj faru la ŝanĝojn en dtd/voko*.dtd; poste faru novan procezujon per `sbin/eldono etikedo`
3. Kreu novan eldonon de `voko-afido`, kiu akceptas kaj kontrolas artikolojn kaj faru novan procezujon per `sbin/eldono etikedo`
4. Kreu novan eldonon de `voko-formiko`,  kiu uzas DTD por transformi XML al la retpaĝoj kaj faru novan procezujon per `sbin/eldono etikedo`
5. Adaptu IMAGE_TAG en la agoj de `revo-fonto/.github` or ekuzi la novajn procezujon de voko-afido kaj voko-formiko
6. Kreu novajn eldonoj de la redaktiloj en voko-araneo kaj voko-cetonio kaj faru novajn kodilojn-malkodilojn por la redaktiloj:   
  - (?) en `voko-grundo` per `npm run build:codec && npm run build:js`. Tio kreas novan `voko_entities.js` kaj `revo-{eldono}-min.js`, kiun vi kopiu al la servilo (post testado) sub `revo/jsc/`
  - per tiu paŝo ankaŭ kreiĝas `voko_entities.pm`, kiun necesas kopii al `voko-araneo/cgi/perllib/revo` resp. sur la servilon: `files/perllib/revo/voko_entities.pm` (ĝi estas uzata de `cgi/vokosubmx.pl` por akcepti kaj enkodigi redaktojn)
  - en voko-cetonio: `swipl -s voko_dtd.pl -g dtd2pl_entities -g halt` - tio kreas voko_entities.pl (Prologo) kaj voko_entities.js (JS por voko-grundo), kion necesas kopii
7. Kreu novan eldonon de `voko-akrido`, kiu uzas DTD por transformi XML al simpla HTML por analizi la artikolojn de Revo...