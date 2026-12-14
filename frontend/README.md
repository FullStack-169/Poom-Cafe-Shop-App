# Poom Café — frontend (React + Vite + TypeScript)

```bash
npm ci
npm run dev      # http://localhost:5173
npm run build    # ตรวจ TypeScript + สร้าง dist/
npm run lint
```

หน้าเว็บโหลดเมนูและออร์เดอร์จาก backend ผ่าน Vite proxy (`vite.config.ts` ส่ง `/api` ไปที่ port 3001)
ให้เปิด backend ใน terminal อีกหน้าก่อน:

```bash
cd ../backend && npm run dev   # port 3001
```

- `src/types.ts` — type `Drink`, `Order`
- `src/components/` — `MenuPage`, `DrinkFilters`, `DrinkList`, `DrinkCard`, `OrderPage`, `OrderForm`, `OrderList`, `AddDrinkForm`, `StaffBar` (ปุ่ม/ช่องใส่ PIN พนักงาน)
- `src/services/` — `http.ts` (requestJson + ApiError), `menuApi.ts`, `orderApi.ts`
