# Mock Testing

*  Mis on „mokid“ testides ja milleks neid vaja on? Mis vahe on mokil, stabil ja spail?

*  Kuidas luua mokk-funktsioon jest.fn()? Mis on vaikekäitumine? Kuidas vaadata kutsungeid (mock.calls)?

*  Mille poolest erineb jest.fn() ja jest.spyOn(obj, 'method')? Millal on spai mõistlikum?

*  Kuidas määrata mokk-käitumist: mockReturnValue, mockReturnValueOnce, mockImplementation, mockResolvedValueOnce? Millal mida kasutada?

*  Kuidas puhastada/taastada mokke: mockClear, mockReset, mockRestore, jest.clearAllMocks, jest.resetAllMocks? Mis vahe on?

*  Kuidas mokkida TERVE moodul: jest.mock('mod')? Kus peab jest.mock(...) asuma ja miks?

*  Mis on „manual mock“ (kataloog __mocks__)? Millal see on parem kui automaatne mokkimine?

*  Kuidas teha osalist mokki: asenda üks funktsioon, ülejäänu jääb päris (jest.requireActual)?

*  Kuidas mokkida taimerid: jest.useFakeTimers, advanceTimersByTime, useRealTimers? Milleks seda vaja on?

*  Kuidas mokkida fetch/axioskutset ja kontrollida toHaveBeenCalledWith ning erinevaid vastuseid mockResolvedValueOnce abil?

*  Kuidas mokkida klasse ja kontrollida mock.instances, konstruktori ja meetodite kutsungeid?

*  Kuidas teha „per-test“ mokkimist: ühes testis mokitud, teises päris? Mooduli vahemälu ja reseti tehnikad.

*  ESM: miks jest.mock ESM-is ei „hoisti“ nagu CJS-is? Kuidas õigesti mokkida ESM-mooduleid (unstable_mockModule, dünaamiline await import)?

*  Levinud vead ESM/CJS mokkides (nt „… is not a function“, varajane import, moodulivahemälu). Kuidas diagnoosida?

*  Millal mokid teevad kahju: haprad testid, lahknemine tegelikkusest. Alternatiivid: MSW/kontraktitestid.а
