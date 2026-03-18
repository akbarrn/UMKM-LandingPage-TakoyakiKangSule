# 🍡 Takoyaki Kang Sule - Landing Page

Landing page modern untuk **Takoyaki Kang Sule** - Takoyaki favorit di Cikaret dengan desain eye-catching dan user experience yang optimal.

![Takoyaki Kang Sule](https://img.shields.io/badge/Takoyaki-Kang%20Sule-green) ![Version](https://img.shields.io/badge/version-1.0.0-blue) ![Status](https://img.shields.io/badge/status-complete-success)

## ✨ Fitur Utama

- 🎨 **Desain Modern** - Tampilan eye-catching dengan font Arimo dan warna hijau yang menarik
- 📱 **Responsive** - Tampilan optimal di semua perangkat (desktop, tablet, mobile)
- 🚀 **Multi-Halaman** - Navigasi yang jelas antar halaman (Home, About, Menu, Testimonials, Contact)
- ⚡ **Fast Loading** - Optimasi performa untuk loading time yang cepat
- 🎯 **SEO Friendly** - Struktur HTML semantik dan meta tags yang lengkap
- 💫 **Smooth Animations** - Scroll reveal animations dan hover effects yang smooth
- 🛒 **Menu Interaktif** - Fitur Add to Cart dengan toast notification
- 📞 **Call-to-Action** - Integrasi WhatsApp untuk pemesanan langsung

## 📋 Halaman yang Tersedia

| Halaman | Deskripsi |
|---------|-----------|
| **index.html** | Halaman utama dengan hero section, brands, features, menu, packages, testimonials, dan CTA |
| **home.html** | Versi home page yang terpisah |
| **about.html** | Halaman About dengan cerita Kang Sule dan fitur utama |
| **menu.html** | Halaman Menu lengkap dengan semua varian takoyaki dan paket hemat |
| **testimonials.html** | Halaman Testimonials dengan ulasan pelanggan |
| **contact.html** | Halaman Contact dengan informasi lokasi dan jam operasional |

## 🛠️ Teknologi yang Digunakan

- **HTML5** - Struktur halaman semantik
- **CSS3** - Styling dengan custom CSS variables
- **JavaScript** - Interaktivitas dan animations
- **Google Fonts** - Font Arimo by Steve Matteson
- **Unsplash** - High-quality images

## 📁 Struktur File

```
landing-page-kang-sule/
│
├── index.html              # Halaman utama (single page)
├── home.html               # Halaman Home terpisah
├── about.html              # Halaman About
├── menu.html               # Halaman Menu
├── testimonials.html       # Halaman Testimonials
├── contact.html            # Halaman Contact
├── style.css               # File CSS utama
├── script.js               # File JavaScript
└── README.md               # Dokumentasi ini
```

## 🎨 Desain & Styling

### Color Palette
```css
--green-dark: #0f3d3e      /* Warna utama dark green */
--green-mid: #1a5c5e       /* Warna secondary green */
--green-light: #a8f04b     /* Warna accent light green */
--green-pale: #eefcd9      /* Warna background pale green */
--cream: #f7f5f0           /* Warna background cream */
--white: #ffffff           /* Warna putih */
--dark: #0d1a1a            /* Warna dark text */
--text: #2a2a2a            /* Warna text utama */
--text-muted: #6b7b6b      /* Warna text secondary */
```

### Typography
- **Display Font**: Arimo (Designed by Steve Matteson)
- **Body Font**: Arimo
- **Font Weights**: 400, 500, 600, 700

## 🚀 Cara Menggunakan

### 1. Clone atau Download Repository
```bash
git clone <repository-url>
cd landing-page-kang-sule
```

### 2. Buka File HTML
Langsung buka file HTML di browser:
- Double-click `index.html` atau file HTML lainnya
- Atau gunakan Live Server di VS Code

### 3. Deploy ke Web Hosting
Upload semua file ke web hosting Anda:
- File HTML, CSS, dan JavaScript harus diupload
- Pastikan struktur folder tetap sama

## ⚙️ Kustomisasi

### Mengubah Warna
Edit file `style.css` di bagian `:root`:
```css
:root {
  --green-dark: #0f3d3e;      /* Ganti dengan warna Anda */
  --green-light: #a8f04b;     /* Ganti dengan warna Anda */
  /* ... */
}
```

### Mengubah Font
Ganti link Google Fonts di `<head>`:
```html
<link href="https://fonts.googleapis.com/css2?family=Arimo:wght@400;500;600;700&display=swap" rel="stylesheet" />
```

### Mengubah Gambar
Ganti URL gambar di tag `<img>`:
```html
<img src="URL_GAMBAR_BARU" alt="Deskripsi gambar" />
```

### Mengubah Kontak WhatsApp
Ganti nomor WhatsApp di semua link:
```html
<a href="https://wa.me/6281234567890">...</a>
```
Ganti `6281234567890` dengan nomor WhatsApp Anda.

## 📱 Fitur Responsive

Website ini responsive dengan breakpoints:
- **Desktop**: > 1024px
- **Tablet**: 768px - 1024px
- **Mobile**: < 768px

## 🔧 JavaScript Features

### 1. Navbar Scroll Effect
Navbar berubah saat scroll:
- Background blur
- Shadow effect
- Reduced padding

### 2. Mobile Menu
Hamburger menu untuk mobile:
- Toggle navigation
- Smooth animations
- Touch-friendly

### 3. Scroll Reveal Animations
Elements muncul dengan smooth animation saat scroll:
- Fade in effect
- Staggered delays
- Performance optimized

### 4. Add to Cart Function
Fitur tambah ke keranjang:
- Toast notification
- Item tracking
- WhatsApp integration

## 🎯 Navigasi Active State

Halaman aktif ditandai dengan:
- Text color berubah hijau
- Underline tetap visible
- Hover effect tetap active

## 🌐 Browser Support

- ✅ Chrome (recommended)
- ✅ Firefox
- ✅ Safari
- ✅ Edge
- ✅ Opera

## 📸 Platform Availability

Takoyaki Kang Sule tersedia di:
- 🟢 **GrabFood** - Green #00B14F
- 🟢 **GoFood** - Green #00AA13
- 🟠 **ShopeeFood** - Orange #EE4D2D

## 📞 Contact Information

- **Alamat**: Jl. Senopati No.82, Jakarta Selatan
- **WhatsApp**: +62 812 3456 7890
- **Email**: hello@kangsule.com
- **Jam Operasional**:
  - Senin - Jumat: 10:00 - 22:00 WIB
  - Sabtu - Minggu: 09:00 - 23:00 WIB

## 🎉 Credits

- **Design & Development**: Claude Code
- **Font**: Arimo by Steve Matteson (Google Fonts)
- **Images**: Unsplash
- **Icons**: Emoji & SVG

## 📝 License

This project is open source and available under the MIT License.

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

## 📧 Support

For support, email hello@kangsule.com or contact via WhatsApp.

---

Made with ❤️ for Takoyaki Kang Sule
