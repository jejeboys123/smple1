# Files yang Diperlukan untuk Deploy ke Vercel

## File Konfigurasi Utama (WAJIB):
1. **vercel.json** - Konfigurasi deployment Vercel
2. **.vercelignore** - File yang diabaikan saat deployment

## File Aplikasi (semua file project):
- Seluruh folder `client/` 
- Seluruh folder `shared/`
- File `package.json`
- File `vite.config.ts`
- File `tailwind.config.ts`
- File `postcss.config.js`
- File `tsconfig.json`
- File `components.json`

## File Opsional:
- `DEPLOYMENT.md` - Panduan deployment
- `replit.md` - Dokumentasi project

## Cara Deploy:
1. Upload semua file ke GitHub repository
2. Connect repository ke Vercel
3. Vercel otomatis detect konfigurasi dari `vercel.json`
4. Deploy akan menggunakan command: `vite build`
5. Output directory: `dist/public`

## File yang TIDAK perlu di-upload:
- Folder `server/` (tidak dipakai untuk static deployment)
- Folder `node_modules/`
- Folder `dist/`
- Folder `tmp/`
- File `.env`