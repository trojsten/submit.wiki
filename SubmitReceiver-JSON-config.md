Detailná JSONschema je zatiaľ popísaná vo vedľajšej branch `json-widget-and-validation`

Tuto je stručný prehľad obsahu (a ešte neimplementovaného, možného obsahu) JSON config súboru:

- form
	- caption
	- extensions
	- languages (do databazy sa ulozi ako sucast nazvu suboru)
	- (has_text_area)
- external_link

- send_to_judge
- inputs_folder_at_judge

- show_all_details (pri zip submite sa zobrazuju beznym pouzivatelom informacie o kazdom "vstupe")
- show_submitted_file (zobraz zdrojak na stranke submitu)

- (max. velkost suboru) 
- (delay medzi submitmi)
- (secret pre externu appku)

Aby si do configu vedel vonkajší web ukladať svoje dáta, musí sa dať JSONschema loadnúť zo settingov napr. dať sem 
- manually_graded, human / automatic - pre výsledkovu
- precision	- pre funkciu display score, lepšie držať v modeli scoring
