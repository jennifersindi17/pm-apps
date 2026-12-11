# PM Apps – link pendek (GitHub Pages)

Halaman ini hanya meneruskan (redirect) ke web app Apps Script **Production Deployment**.
Semua karyawan cukup membuka satu link GitHub ini, misalnya:

`https://<akun-github>.github.io/pm-apps/`

Link GitHub tidak pernah berubah. Update aplikasi tetap lewat Apps Script
(**Deploy > Manage deployments > Production Deployment > Edit > New version**), sehingga URL `/exec`
juga tetap sama dan `config.js` tidak perlu diubah.

## File
| File | Fungsi |
| --- | --- |
| `index.html` | Halaman pembuka yang langsung mengarahkan ke PM Apps |
| `config.js` | Tempat URL `/exec` Production (diisi sekali) |
| `favicon.png` | Ikon tab browser |

## Link langsung ke halaman tertentu
Parameter diteruskan apa adanya:
- `…/pm-apps/?page=kanban` → Kanban
- `…/pm-apps/?page=timesheet` → Timesheet
- `…/pm-apps/?page=mydash` → My Dashboard

## Kapan config.js perlu diubah?
Hanya bila Anda **membuat deployment baru** (Deploy > New deployment) dan ingin memakai URL barunya.
Ganti `APP_URL`, commit, push – link GitHub untuk user tetap sama.
