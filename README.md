
# WorkTrack Report App

Ứng dụng báo cáo công việc hiện đại được xây dựng bằng React + Vite + Tailwind.

## Tính năng
- Dashboard báo cáo công việc
- Dark / Light mode
- Xuất PDF
- Hiệu ứng animation mượt
- Responsive như ứng dụng mobile
- Có thể cài như app (PWA style)

## Chạy local

```bash
npm install
npm run dev
```

## Build production

```bash
npm run build
```

## Deploy Vercel

1. Push source code lên GitHub
2. Đăng nhập Vercel
3. Import GitHub repository
4. Framework preset: `Vite`
5. Deploy

## Environment

Nếu dùng API key:

```bash
cp .env.example .env
```

## Tech Stack
- React 19
- TypeScript
- Vite
- TailwindCSS
- Framer Motion
