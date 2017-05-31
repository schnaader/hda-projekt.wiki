Quelle ist eine [Anleitung von Microsoft](https://developer.microsoft.com/en-us/windows/mixed-reality/holograms_100).

- Kameraeinstellungen (Inspector von "Main Camera") 
  - Position auf (0, 0, 0) setzen ("Transform")
  - Hintergrund reines Schwarz statt Skybox
    - Clear Flags -> Skybox auf "Solid Color" ändern, im Color Picker RGBA (0,0,0,0) wählen
  - Grenze für nahe Objekte auf 0.3 setzen ("Near Clip Plane")
- Projekteinstellungen (Edit -> Project Settings)
  - Qualitätseinstellung ("Quality")
    - "Windows Store" auf "Fastest"
  - Einstellung "Player"
    - "Windows Store"-Tab im Inspector anwählen
    - "Other Settings" aufklappen
    - Rendering -> Virtual Reality Supported -> Häkchen setzen
    - Vergewissern, dass "Windows Mixed Reality" in der entstandenen Liste aufgeführt ist
