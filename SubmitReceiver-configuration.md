Tuto je stručný prehľad nastavení SubmitReceivera.

Pre presnejší popis vlastností pozri: https://github.com/trojsten/submit/blob/master/submit/models.py#L43

- form
	- caption
	- extensions
	- languages (do databazy sa ulozi ako sucast nazvu suboru)
	- (has_text_area)
- external_link
- allow_external_submits
- token

- send_to_judge
- inputs_folder_at_judge

- show_all_details (pri zip submite sa zobrazuju beznym pouzivatelom informacie o kazdom "vstupe")
- show_submitted_file (zobraz zdrojak na stranke submitu)

- (max. velkost suboru) 
- (delay medzi submitmi)

Čo sem nepatrí
- manually_graded, human / automatic - výsledkovka si podľa ostatných nastavení určí, kam zarátať body z receivera
- precision pre funkciu display score, lepšie držať v modeli task / scoring
