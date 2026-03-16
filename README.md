# Sistem Klinik — Static Portfolio Showcase

Sistem manajemen klinik dengan dua subsistem utama:
- **POS (Point of Sale)** — Kasir restoran/klinik
- **APM (Anjungan Pendaftaran Mandiri)** — Kiosk registrasi mandiri pasien

## Halaman

### Main
| Halaman | URL |
|---|---|
| Login | login.html |
| Dashboard | home.html |
| Report | report/report1.html |

### POS Kasir
| Halaman | URL |
|---|---|
| POS Dashboard | pos/dashboard.html |
| POS Menu (Pilih Item) | pos/menu.html |
| Riwayat Transaksi | pos/riwayat.html |

### APM Kiosk
| Halaman | URL |
|---|---|
| Layar Utama | apm/index.html |
| Informasi Klinik | apm/informasi.html |
| Pasien Baru | apm/pasien-baru.html |
| Pendaftaran (Pasien Lama) | apm/pendaftaran.html |
| Kode Booking | apm/kode-booking.html |

### Admin
| Halaman | URL |
|---|---|
| User | sistem/admin/user/index.html |
| Autorisasi | sistem/admin/role/index.html |
| Perusahaan | sistem/admin/company/index.html |
| Daerah | sistem/admin/region/index.html |
| Kode Sistem | sistem/admin/code/index.html |
| Log Aktivitas | sistem/admin/log-activity/index.html |

## Teknologi Original
- Laravel 8, PHP 8, MySQL
- Limitless Bootstrap Theme (POS layout)
- Bootstrap Icons, Highcharts
- APM: kiosk touchscreen standalone
- Multi-bahasa (id/en) via Laravel Lang
