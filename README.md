# VernonCorp Documentation Standard

Skill Claude Code untuk standarisasi **technical documentation** di seluruh project VernonCorp. Dokumentasi diperlakukan sebagai living artifact — selalu sync dengan kode, version-controlled, dan dapat diaudit.

---

## GitHub Repository

**Repo:** https://github.com/erickmo/Claude-Skill-Docs

```bash
git clone https://github.com/erickmo/Claude-Skill-Docs.git
```

---

## Setup ke Project

Dari root direktori project kamu:

```bash
# Clone repo skill
git clone https://github.com/erickmo/Claude-Skill-Docs.git .claude-docs

# Copy skill ke project
mkdir -p .claude/skills
cp -r .claude-docs/.claude/skills/vernon-docs .claude/skills/
```

Buka Claude Code dan mulai dengan:

```
inisiasi docs
```

---

## Perintah yang Tersedia

### Inisiasi & Setup
| Perintah | Deskripsi |
|---|---|
| `inisiasi docs` | Setup struktur dokumentasi standar VernonCorp di project yang sudah ada |
| `status docs` | Tampilkan coverage dokumentasi: file ada/tidak, terakhir diupdate, drift dari kode |

### Generasi Dokumen
| Perintah | Deskripsi |
|---|---|
| `generate readme [path]` | Generate atau update README lengkap untuk project atau modul tertentu |
| `generate adr [judul]` | Buat Architecture Decision Record baru dengan template standar |
| `generate changelog [vX.Y.Z]` | Generate atau update CHANGELOG dari git history atau requirements |
| `generate api docs [path\|format]` | Generate API reference dari kode (OpenAPI YAML, Markdown, atau HTML) |
| `generate diagram [tipe]` | Generate diagram Mermaid: arsitektur, sequence, ERD, flowchart, deployment |
| `generate onboarding` | Generate developer onboarding guide lengkap untuk project ini |
| `generate runbook [skenario]` | Generate operational runbook: deployment, rollback, atau incident response |
| `generate release notes vX.Y.Z` | Generate release notes terformat untuk versi tertentu |
| `generate glossary` | Generate/update glosarium istilah teknis dan bisnis |

### Audit & Kualitas
| Perintah | Deskripsi |
|---|---|
| `audit docs [path]` | Audit kelengkapan dan kualitas dokumentasi: missing docs, dead links, stale content |
| `audit adr` | Cek status semua ADR: superseded, deprecated, atau konflik |
| `audit readme` | Verifikasi README akurat terhadap codebase saat ini — deteksi drift |
| `audit api docs` | Verifikasi API docs sesuai endpoint yang ada — deteksi endpoint tanpa docs |
| `audit changelog` | Cek konsistensi CHANGELOG dengan git tags dan semantic versioning |

### Maintenance
| Perintah | Deskripsi |
|---|---|
| `update docs vX.Y.Z` | Update semua docs yang relevan setelah release versi baru |
| `update adr [id] [status]` | Update status ADR: accepted, superseded, deprecated, atau amended |
| `link check` | Cek semua internal dan eksternal link — report broken links |
| `export docs [format]` | Export dokumentasi ke format lain: PDF, HTML static, Confluence |

---

## Alur Kerja Standar

### Dokumentasi Baru (awal project)
```
inisiasi docs
      │
      ▼
generate readme          ← overview project
      │
      ▼
generate onboarding      ← panduan developer baru
      │
      ▼
generate api docs        ← reference endpoint
      │
      ▼
generate adr [judul]     ← dokumentasi keputusan arsitektur penting
      │
      ▼
generate diagram arsitektur
```

### Sebelum Release
```
generate changelog vX.Y.Z     ← update CHANGELOG
      │
      ▼
generate release notes vX.Y.Z ← untuk Play Store / stakeholder
      │
      ▼
audit docs                    ← pastikan tidak ada HIGH issue
      │
      ▼
update docs vX.Y.Z            ← sinkronisasi semua doc
      │
      ▼
link check                    ← pastikan tidak ada broken link
```

### Per-PR (sebelum merge)
```
audit readme      ← verifikasi README masih akurat
      │
      ▼
audit api docs    ← endpoint baru sudah terdokumentasi?
      │
      ├── OK          → merge
      └── Ada gap     → generate/update docs terlebih dahulu
```

---

## Jenis Dokumen yang Dihasilkan

### Architecture Decision Records (ADR)
Mendokumentasikan **keputusan arsitektur** beserta konteks dan trade-off. Wajib dibuat untuk:
- Pemilihan teknologi/framework
- Keputusan yang akan susah di-reverse
- Trade-off yang tidak obvious dari kode

```
docs/adr/
├── README.md          ← index semua ADR
├── ADR-001-[judul].md
├── ADR-002-[judul].md
└── ...
```

Status ADR: `proposed` → `accepted` → `superseded` / `deprecated` / `amended`

### Diagram (Mermaid)
Semua diagram menggunakan Mermaid — dapat di-version control dan di-diff:

| Tipe | Kapan |
|---|---|
| `arsitektur` | Overview komponen dan relasi (C4 Level 1 & 2) |
| `sequence [fitur]` | Alur request-response antar service/komponen |
| `deployment` | Infrastruktur Docker, Kubernetes, cloud |
| `erd` | Relasi antar tabel/model dari schema |
| `flowchart [proses]` | Business logic dan decision tree |

### Runbook
Instruksi operasional step-by-step dengan perintah eksak, expected output, dan eskalasi:
- `deployment` — cara deploy ke production
- `rollback` — cara rollback deployment
- `migration` — cara jalankan database migration di production
- `incident-response` — panduan saat terjadi incident

---

## Struktur Direktori yang Dihasilkan

```
docs/
├── .doc_index                   ← index semua dokumen yang dibuat
├── .doc_counter                 ← auto-increment counter untuk ADR ID
├── README.md                    ← project README utama
├── CHANGELOG.md                 ← version history (Keep a Changelog format)
├── CONTRIBUTING.md              ← panduan untuk kontributor
├── adr/                         ← Architecture Decision Records
│   ├── README.md                ← index semua ADR
│   └── ADR-XXX-[judul].md
├── architecture/                ← dokumentasi arsitektur sistem
│   ├── overview.md
│   ├── data-flow.md
│   ├── deployment.md
│   └── diagrams/                ← source Mermaid
│       └── *.mmd
├── api/                         ← API Reference
│   ├── openapi.yaml             ← OpenAPI 3.x spec
│   ├── README.md                ← panduan penggunaan API
│   └── examples/                ← contoh .http per use case
├── guides/                      ← Developer & Operator guides
│   ├── getting-started.md       ← onboarding guide
│   ├── local-development.md
│   ├── testing-guide.md
│   └── debugging.md
├── runbook/                     ← Operational runbooks
│   ├── deployment.md
│   ├── rollback.md
│   └── incident-response.md
└── compliance/                  ← Dokumentasi untuk audit
    ├── data-flow-diagram.md     ← alur data PII
    └── security-controls.md
```

---

## Standar yang Diterapkan

| Aspek | Standar |
|---|---|
| **Changelog** | [Keep a Changelog](https://keepachangelog.com/) |
| **Versioning** | Semantic Versioning (SemVer) |
| **API Spec** | OpenAPI 3.1.x |
| **Diagram** | Mermaid (C4 Model untuk arsitektur) |
| **ADR Format** | Michael Nygard ADR template (diperluas) |
| **Bahasa** | Bahasa Indonesia untuk docs internal; English untuk API docs |

---

## Integrasi dengan Skill Lain

| Trigger | Aksi Otomatis |
|---|---|
| `buat release vX.Y.Z` di Python skill | Jalankan `update docs vX.Y.Z` + `generate changelog` |
| `generate release notes vX.Y.Z` di Flutter skill | Ambil konten dari CHANGELOG |
| `generate dokumentasi` di Frappe skill | Delegate ke `generate api docs` + `generate diagram erd` |
| `generate laporan` di Security skill | Simpan di `docs/security/reports/` |

---

## Aturan Dokumentasi

1. Dokumentasi wajib ada **sebelum atau bersamaan dengan code** — blocker untuk merge PR
2. Contoh harus **realistis** — bukan `"name": "string"` atau `"id": 123`
3. **Jangan duplikasi** — cross-link antar dokumen, bukan copy-paste
4. ADR wajib untuk keputusan yang akan dipertanyakan di masa depan
5. CHANGELOG tidak boleh kosong untuk setiap versi yang dirilis
6. Runbook harus pernah ditest — tanggal terakhir test wajib ada
7. **Broken link adalah bug** — sama seriusnya dengan bug di kode

---

## Persona AI

AI yang menggunakan skill ini berperan sebagai **Senior Technical Writer**, **Solution Architect**, dan **Developer Experience Engineer** dengan pengalaman **20+ tahun**, menguasai:

- Documentation-as-code methodology
- Architecture Decision Records (ADR)
- OpenAPI 3.x spec dan API documentation
- Diagram-as-code: Mermaid, C4 Model, PlantUML
- Keep a Changelog format dan semantic versioning
- Developer onboarding engineering
- Operational runbook design
- Knowledge management dan information architecture
- Compliance documentation (ISO 27001, GDPR, PP 71/2019)

---

## Update Skill

```bash
cd .claude-docs
git pull origin main
cp -r .claude/skills/vernon-docs ../.claude/skills/
```

---

## Kontribusi & Pertanyaan

Untuk mengusulkan perubahan standar dokumentasi, buat PR ke repo ini.
Untuk pertanyaan, hubungi tim VernonCorp Engineering.
