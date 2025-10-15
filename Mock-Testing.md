# Mock Testing

###    Mis on „mokid“ testides ja milleks neid vaja on? Mis vahe on mokil, stabil ja spail?

Mock (võlts) on testides kasutatav objekt/funktsioon, mis simuleerib päris objekti või funktsiooni käitumist teie kontrolli all. See võimaldab eraldada testitav kood oma sõltuvustest (nt API-kõned, andmebaas, konfiguratsioon) ning kontrollida, kuidas sõltuvused kutsutakse, milliste argumentidega jne.

Spy on eriliik mockist — see jälgib (spioonib) juba olemasoleva funktsiooni kutsumisi (nt kui tahad teada, et päris meetod kutsuti). Spy võib kas säilitada originaalne implementeerimine või asendada selle teisega. 

Stub (stabi) tavaliselt tähendab funktsiooni, mis asendab päris funktsiooni, kuid pigem lihtsalt tagastab ette määratud väärtuse, ilma keerulise loogikata. Mõnes kontekstis stub = “lihtne mock” või mock, millele ei ole vaja logikat. (JavaScript’i testiraamistikes ei ole sageli selget eristust “stub” ja “mock” vahel — mõnikord kasutatakse stub’i lihtsalt mocki lihtsama vormina.)

###   Kuidas luua mokk-funktsioon jest.fn()? Mis on vaikekäitumine? Kuidas vaadata kutsungeid (mock.calls)?ˇ

**jest.fn()**

jest.fn() loob uue mock funktsiooni. Kui jest.fn() kutsutakse ilma argumendita (ehk ei anna algset implementeerimist), siis vaikimisi tagastab see undefined iga kord, kui kutsutakse. Võid anda jest.fn(implementation) ka argumenti — see on lühivorm jest.fn().mockImplementation(implementation).

**mock.calls ja mock.instances**

mock.calls on massiiv, mis salvestab iga mocki kutsungi argumentide massiivi. Näiteks, kui kutsud myMock('a', 'b') ja myMock('x'), siis myMock.mock.calls võib olla midagi sellist:

### *  Mille poolest erineb jest.fn() ja jest.spyOn(obj, 'method')? Millal on spai mõistlikum?

jest.fn() loob täiesti uue mock funktsiooni, mida kasutad kus iganes — see ei ole seotud eelmise olemasoleva objektiga.

jest.spyOn(obj, 'method') teisendab juba olemasoleva objekti meetodi “spy-ks” — see tähendab, et saad jälgida, kuidas seda meetodit kutsutakse, ja vajadusel asendada selle implementatsiooni. 

Kui teed spyOn ilma mockImplementation, siis vaikimisi spy jätkab kasutamist originaalset implementeerimist, samas kui sa saad jälgida kutsungeid. 

spyOn võimaldab hiljem mockRestore() abil taastada originaalse meetodi.

**Millal spy on mõistlikum?**

Kui tahad testida, et mingi reaalne meetod kutsutakse, aga sa ei soovi seda täielikult mo’kida.

Kui tahad osaliselt üle kirjutada implementatsiooni, aga üldiselt säilitada sama klassi või objekti kontekst.

Kui meetod on osa objekti või klassi, mida ei taha asendada täielikult uue mocki abil.

### *  Kuidas määrata mokk-käitumist: mockReturnValue, mockReturnValueOnce, mockImplementation, mockResolvedValueOnce? Millal mida kasutada?

mockReturnValue(value) — iga kord, kui mock kutsutakse, tagastab value. 

mockReturnValueOnce(value) — tagastab value ainult ühe korra, esimese kutsungi puhul; järgmistel kordadel kasutab kas mockReturnValue väärtust või undefined (kui see pole seatud). 



mockImplementation(fn) — annab mockile tegeliku funktsiooni käitumise. See funktsioon käivitub iga kord, kui mock kutsutakse. 


mockImplementationOnce(fn) — seadistab ühe versiooni implementeerimist just üheks kutsungiks (võid kettida mitme mockImplementationOnce). 
deltice.github.io


mockResolvedValueOnce(value) — mugav meetod asünkroonsete funktsioonide puhul (promise). See tagastab Promise.resolve(value) ühe korra. 


mockRejectedValueOnce(error) — tagastab ühe korra promise’i, mis lükkab vea (reject). 

**Millal mida kasutada?**

Kui tahad alati sama väärtust tagastada iga testis — mockReturnValue.

Kui tahad, et esimesed paar kutsungit tagastaksid erinevad väärtused — mockReturnValueOnce või mockImplementationOnce.

Kui tahad kontrollida argumente ja loogikat — mockImplementation(fn) või mockImplementationOnce(fn).

Kui testid asünkroonset koodi, mis naudib await, kasuta mockResolvedValueOnce / mockRejectedValueOnce sobiva väärtusega.


### *  Kuidas puhastada/taastada mokke: mockClear, mockReset, mockRestore, jest.clearAllMocks, jest.resetAllMocks? Mis vahe on?


Mockide puhastamine/taastamine on oluline, et testid ei mõjutaks üksteist.

mockClear() — puhastab ainult kutsungite ja instantside info (mock.calls, mock.instances), kuid jätab mocki implementeerimise alles. 

mockReset() — teeb mockClear() + eemaldab ka kõik mocki implementeerimised, st mock läheb tagasi algsesse olekusse (tagastab undefined). 

mockRestore() — ainult töötav spy (ehk jest.spyOn) puhul taastab originaalse meetodi (kui on olemas). Kui mock loodi jest.fn() käsitsi, mockRestore() ei tee originaali tagasipanemist. 

jest.clearAllMocks() — automaatselt kutsub kõigi testides olevate mockide mockClear(). 


jest.resetAllMocks() — automaatselt kutsub kõigi mockide mockReset().


### *  Kuidas mokkida TERVE moodul: jest.mock('mod')? Kus peab jest.mock(...) asuma ja miks?

jest.mock('moduleName') ütleb Jest-ile, et kõik importid sellest moodulist tuleks mockida automaatselt (automaatsed mockid). 


jest.mock kutse hoisted‘akse testifaili algusesse (ehk see tõstetakse enne kõiki import-laused). Seetõttu ei saa testides importi enne jest.mock-i kasutada, sest statilised importid on juba laetud. 


Kui tahad mooduli teatud osa vaikimisi mockida, võid kasutada jest.mock('moduleName', () => mockFactory) — see võimaldab defineerida, kuidas mockitud moodul välja näeb (näiteks millised funktsioonid on mocks ja millised säilitatakse originaalid). 


Kui moodul on ESM perspektiivist, võib jest.mock tavapärasel viisil mitte “hoistuda”, ja peab kasutama jest.unstable_mockModule.

### *  Mis on „manual mock“ (kataloog __mocks__)? Millal see on parem kui automaatne mokkimine?

jest.mock('moduleName') ütleb Jest-ile, et kõik importid sellest moodulist tuleks mockida automaatselt (automaatsed mockid). 

jest.mock kutse hoisted‘akse testifaili algusesse (ehk see tõstetakse enne kõiki import-laused). Seetõttu ei saa testides importi enne jest.mock-i kasutada, sest statilised importid on juba laetud. 

Kui tahad mooduli teatud osa vaikimisi mockida, võid kasutada jest.mock('moduleName', () => mockFactory) — see võimaldab defineerida, kuidas mockitud moodul välja näeb (näiteks millised funktsioonid on mocks ja millised säilitatakse originaalid). 


Kui moodul on ESM perspektiivist, võib jest.mock tavapärasel viisil mitte “hoistuda”, ja peab kasutama jest.unstable_mockModule.

### *  Kuidas teha osalist mokki: asenda üks funktsioon, ülejäänu jääb päris (jest.requireActual)?

Seda nimetatakse “partial mocking”. Sa võid mockida ainult osa moodulist ja säilitada ülejäänud reaalse funktsionaalsuse. Seda saad teha jest.requireActual abil, mis laadib originaalse mooduli, ja siis combinidad mockitud osad koos reaalsega.

### *  Kuidas mokkida taimerid: jest.useFakeTimers, advanceTimersByTime, useRealTimers? Milleks seda vaja on?

Kuidas mokkida taimerid: jest.useFakeTimers, advanceTimersByTime, useRealTimers? Milleks seda vaja on?

jest.useFakeTimers() — ütleb Jest-ile, et kõik ajafunktsioonid (setTimeout, setInterval, Date, jne) mockitakse ja kontrollitakse Jest’i poolt. 

Kui kasutad fake timers, saad “liikuda ajas edasi” käsitsi, kasutades:

jest.advanceTimersByTime(ms) — edendab “virtuaalset” aega ms võrra, mis põhjustab ajastatud callbackide käivitumise.

jest.runAllTimers(), jest.runOnlyPendingTimers() jms ehk kõik või osad ajataimerid käima panna.

Kui tahad ajafunktsioonid tagasi pärisolekusse tuua — jest.useRealTimers().

Need tehnikad on kasulikud olukordades, kus kood kasutab setTimeout, setInterval või muid ajapõhiseid asünkroonseid operatsioone, ja sa tahad testides kontrollida nende käivitumist ilma päris ootamiseta.

### *  Kuidas mokkida fetch/axioskutset ja kontrollida toHaveBeenCalledWith ning erinevaid vastuseid mockResolvedValueOnce abil?


Yks lihtne mustrit saab selle jaoks kasutada ja see on järgmine

_import axios from 'axios';_
_jest.mock('axios');_

_test('fetches data', async () => {_
  _axios.get.mockResolvedValueOnce({ data: { result: 123 } });_

  _const res = await someFunctionThatCallsAxios();_
  _expect(res).toEqual(123);_
  _expect(axios.get).toHaveBeenCalledWith('/api/endpoint');_
_});_


Siin jest.mock('axios') muudab axios.get mock-funktsiooniks, ja sa saad mockResolvedValueOnce abil määrata, mida see returnib. 

**fetch**

Kui kasutad aga fetch, peab mockima kas globaalse fetchi või spetsiaalse fetch wrapperi.






### *  Kuidas mokkida klasse ja kontrollida mock.instances, konstruktori ja meetodite kutsungeid?

Jest saab mockida ES6 klasse:

Kui teed jest.mock('./MyClass'), Jest asendab klassi mock konstruktoriga ja kõik meetodid mock-funktsioonidega. See võimaldab kontrollida, mitu korda konstruktorit kutsuti, milliseid meetodeid kutsuti jne. 

Saad kasutada mock.instances array’t selleks, et pääseda ligi üksikutele instantsidele ja nende meetoditele:

### *  Kuidas teha „per-test“ mokkimist: ühes testis mokitud, teises päris? Mooduli vahemälu ja reseti tehnikad.

Kuna jest.mock(...) hoistatakse testifaili algusesse, see kehtib kogu faili kohta. Kuid võid mocki käitumist muuta igas testis eraldi, kasutades mockImplementation või mockReturnValueOnce jne. 

Kui tahad, et testifailis ühes testis kasutataks originaal (päris) moodulit ja teises mocki, saad kasutada jest.resetModules() (mis tühjendab Node.js modulivahemälu) + dünaamiline import:

### *  ESM: miks jest.mock ESM-is ei „hoisti“ nagu CJS-is? Kuidas õigesti mokkida ESM-mooduleid (unstable_mockModule, dünaamiline await import)?

### *  Levinud vead ESM/CJS mokkides (nt „… is not a function“, varajane import, moodulivahemälu). Kuidas diagnoosida?

*  Millal mokid teevad kahju: haprad testid, lahknemine tegelikkusest. Alternatiivid: MSW/kontraktitestid.а
