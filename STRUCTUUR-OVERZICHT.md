# Claudine Development Structuur - DEFINITIEF

**Datum**: 2025-11-08  
**Status**: ✅ Volledig - Alle apps aanwezig

## Definitieve Locatie: D:\dev\Claudine

**Toegang via symlink**: `~/dev-claudine`

```
D:\dev\Claudine\
├── Claudine-Voice/                      # ✅ Voice assistant (v1.0.0+34)
│   ├── .git/                            # Git: franklab/Claudine-Voice
│   ├── lib/                             
│   ├── android/                         
│   └── pubspec.yaml                     
│
├── Claudine-Scan/                       # ✅ Document scanning app (24MB)
│   ├── lib/
│   ├── android/
│   └── pubspec.yaml
│
├── Claudine-NFC-blocker/                # ✅ NFC blocker app (8.3MB)
│   ├── lib/
│   ├── android/
│   └── pubspec.yaml
│
├── Claudine-Documentflow/               # ✅ Document management
│   ├── lib/
│   └── pubspec.yaml
│
├── Claudine-pERP/                       # ✅ ERP integration (116KB)
│   ├── lib/
│   └── pubspec.yaml
│
├── Claudine-Voice-Notes-Feature-Backup/ # Notes feature backup
│   ├── notes_api.dart
│   └── notes_list_screen.dart
│
├── builds/                              # APK build outputs
├── CODE_REVIEW_2025-11-07.md
├── STRUCTUUR-OVERZICHT.md              # Dit document
└── github-push.sh

```

## Alle Apps Aanwezig ✅

| App | Size | Status | Beschrijving |
|-----|------|--------|--------------|
| **Claudine-Voice** | 857MB | ✅ Actief | Voice assistant (git configured) |
| **Claudine-Scan** | 24MB | ✅ Actief | Document scanning |
| **Claudine-NFC-blocker** | 8.3MB | ✅ Actief | NFC blocker |
| **Claudine-Documentflow** | 0 | ✅ Actief | Document workflow |
| **Claudine-pERP** | 116KB | ✅ Actief | ERP integration |

## Werken met Apps

### Via Symlink (aanbevolen)
```bash
cd ~/dev-claudine/Claudine-Voice
cd ~/dev-claudine/Claudine-Scan
cd ~/dev-claudine/Claudine-NFC-blocker
```

### Direct
```bash
cd /mnt/d/dev/Claudine/Claudine-Voice
cd /mnt/d/dev/Claudine/Claudine-Scan
```

### Build
```bash
cd ~/dev-claudine/Claudine-Voice
flutter build apk --release
```

## Git Repositories

- **Claudine-Voice**: `https://github.com/franklab/Claudine-Voice.git`
- **Andere apps**: Nog geen git repository

## Migratie Details

**Van**: `C:\Users\frank\OneDrive - Madano BV\Lab\Claudine\`  
**Naar**: `D:\dev\Claudine\`  
**Datum**: 2025-11-08  

**Reden**: 
- Snellere builds (geen OneDrive sync)
- Betere organisatie
- Gescheiden van franklab repo
- Alle apps op één plek

## Voordelen Nieuwe Structuur

- ✅ **Alle apps samen**: Overzichtelijk in één directory
- ✅ **Geen OneDrive overhead**: Direct op D: drive
- ✅ **Snelle toegang**: Via `~/dev-claudine` symlink
- ✅ **Veilig**: Backup beschikbaar in `/mnt/d/dev/backups/`
- ✅ **Git ready**: Claudine-Voice heeft eigen repository

## Volgende Stappen

1. **Git setup** voor andere apps (Scan, NFC, etc.)
2. **GitHub repositories** aanmaken voor elke app
3. **Build scripts** voor geautomatiseerde builds
4. **CI/CD** pipeline voor releases

---

**Documentatie**: `/mnt/d/dev/Claudine/STRUCTUUR-OVERZICHT.md`  
**Backup**: `/mnt/d/dev/backups/franklab-migration-2025-11-08/`
