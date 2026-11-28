# POS Uygulaması

Küçük işletmeler için satış noktası (POS) uygulaması. Ürünleri kategoriye göre listeleyip sepete ekleyebilir, fatura kesip yazdırabilir, müşteri faturalarını ve satış istatistiklerini görebilirsiniz.

## Özellikler

- Kategori ve ürün yönetimi
- Sepet, toplam hesaplama ve fatura oluşturma
- Fatura yazdırma ve müşteri listesi
- Grafiklerle satış istatistikleri
- Kayıt ve giriş (şifreler bcrypt ile saklanır)

## Teknolojiler

| Katman | Teknoloji |
| --- | --- |
| Frontend (`client/`) | React 19, Vite, Ant Design, Ant Design Charts, Tailwind CSS, React Router |
| Backend (`api/`) | Node.js, Express 5, Mongoose (MongoDB), bcrypt |

## Kurulum

Backend:

```bash
cd api
npm install
# api/.env dosyasına MONGO_URI=<mongodb bağlantı adresi> ekleyin
npm start            # http://localhost:5000
```

Frontend:

```bash
cd client
npm install
npm run dev
```

## API uçları

| Yol | Açıklama |
| --- | --- |
| `/api/categories` | Kategoriler |
| `/api/products` | Ürünler |
| `/api/bills` | Faturalar |
| `/api/auth` | Kayıt ve giriş |
| `/api/users` | Kullanıcılar |
