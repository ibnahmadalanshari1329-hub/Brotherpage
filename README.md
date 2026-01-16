# Brotherpage
Jasa pembuatan website profesional, Landing page UMKM, dan undangan digital. Admin responsif dan desain estetik 
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>BrotherPage | Jasa Web Kreatif</title>
    
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
    <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;600;800&family=Playfair+Display:wght@700&display=swap" rel="stylesheet">
    <link href="https://unpkg.com/aos@2.3.1/dist/aos.css" rel="stylesheet">
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.1/font/bootstrap-icons.css">
    
    <style>
        :root { --bright-green: #32CD32; --white: #ffffff; }
        body { font-family: 'Plus Jakarta Sans', sans-serif; background: #ffffff; color: #2c3e50; overflow-x: hidden; }
        .batik-overlay { background-image: url('https://www.transparenttextures.com/patterns/cloud-grid.png'); background-attachment: fixed; }

        /* Navbar */
        .navbar { background: rgba(255, 255, 255, 0.95); backdrop-filter: blur(15px); border-bottom: 1px solid #eee; padding: 15px 0; z-index: 1000; }
        .brand-icon { background: var(--bright-green); color: white; padding: 5px 10px; border-radius: 12px; margin-right: 10px; }
        .navbar-brand { font-weight: 800; display: flex; align-items: center; color: #1a1a1a !important; }
        .nav-link i { color: var(--bright-green); margin-right: 5px; }

        /* Hero & Sambutan */
        .hero-section {
            padding: 160px 0 100px;
            background: linear-gradient(rgba(255, 255, 255, 0.8), rgba(255, 255, 255, 0.8)), 
                        url('https://images.unsplash.com/photo-1460925895917-afdab827c52f?auto=format&fit=crop&q=80&w=2015');
            background-size: cover; background-attachment: fixed;
        }
        .hero-card { background: rgba(255, 255, 255, 0.7); border: 1px solid rgba(255, 255, 255, 0.5); backdrop-filter: blur(20px); border-radius: 50px; padding: 80px 40px; }
        .text-gradient { background: linear-gradient(45deg, #1d4d1d, var(--bright-green)); -webkit-background-clip: text; -webkit-text-fill-color: transparent; font-family: 'Playfair Display', serif; font-weight: 700; }

        /* Service Cards */
        .minimal-service { border: none; background: #fff; padding: 20px; border-radius: 20px; transition: 0.3s; border: 1px solid #f0f0f0; height: 100%; }
        .minimal-service:hover { border-color: var(--bright-green); transform: translateY(-5px); }
        .minimal-service i { font-size: 1.8rem; color: var(--bright-green); margin-bottom: 10px; display: block; }

        /* Testimonial */
        .testi-section { padding: 80px 0; background: #1a3a1a; color: white; border-radius: 60px 60px 0 0; }
        .testi-card { background: rgba(255, 255, 255, 0.08); border-radius: 25px; padding: 30px; height: 100%; display: flex; flex-direction: column; justify-content: space-between; }
        .stars { color: #FFD700; font-size: 0.85rem; margin-bottom: 15px; }
        .stars-gray { color: #555; }

        /* Footer */
        .sosmed-wrapper { display: flex; justify-content: center; gap: 25px; flex-wrap: wrap; }
        .sosmed-item { display: inline-flex; align-items: center; gap: 10px; font-weight: 700; text-decoration: none; color: #2c3e50; }
        .bi-instagram { color: #E1306C; } .bi-youtube { color: #FF0000; } .bi-tiktok { color: #000000; }
    </style>
</head>
<body class="batik-overlay">

    <nav class="navbar navbar-expand-lg fixed-top">
        <div class="container">
            <a class="navbar-brand" href="#">
                <div class="brand-icon"><i class="bi bi-display"></i></div>
                BROTHER<span style="color: var(--bright-green)">PAGE</span>
            </a>
            <div class="ms-auto">
                <ul class="navbar-nav flex-row gap-3 fw-bold">
                    <li class="nav-item"><a class="nav-link" href="#layanan"><i class="bi bi-cart-fill"></i> Pesan</a></li>
                    <li class="nav-item"><a class="nav-link" href="#testimoni"><i class="bi bi-chat-dots-fill"></i> Testimoni</a></li>
                </ul>
            </div>
        </div>
    </nav>

    <header class="hero-section">
        <div class="container">
            <div class="hero-card shadow-sm" data-aos="fade-right">
                <div class="d-md-flex align-items-center gap-4">
                    <div class="display-1 text-success d-none d-md-block"><i class="bi bi-display"></i></div>
                    <div>
                        <h5 class="text-success fw-bold mb-2">Halo! Selamat Datang di BrotherPage 👋</h5>
                        <h1 class="display-3 text-gradient mb-3">Wujudkan Website Impian Anda Bersama Kami.</h1>
                        <p class="lead text-muted mb-4">Kami siap membantu transformasi digital bisnis Anda dengan desain yang estetik dan profesional. Mari buat sesuatu yang luar biasa!</p>
                        <a href="#layanan" class="btn btn-success rounded-pill px-5 py-3 fw-bold shadow">Lihat Layanan Kami</a>
                    </div>
                </div>
            </div>
        </div>
    </header>

    <section class="py-5" id="layanan">
        <div class="container text-center">
            <h2 class="fw-800 mb-2">Pilihan Solusi Digital</h2>
            <p class="text-muted mb-5">Silakan pilih jenis website yang sesuai dengan kebutuhan bisnis atau personal Anda.</p>
            <div class="row g-3">
                <div class="col-md-4 col-6"><div class="minimal-service"><i class="bi bi-cart4"></i><h6>Landing Page Jualan</h6></div></div>
                <div class="col-md-4 col-6"><div class="minimal-service"><i class="bi bi-shop"></i><h6>Toko Online UMKM</h6></div></div>
                <div class="col-md-4 col-6"><div class="minimal-service"><i class="bi bi-person-badge"></i><h6>Web Portofolio</h6></div></div>
                <div class="col-md-4 col-6"><div class="minimal-service"><i class="bi bi-envelope-heart"></i><h6>Undangan Digital</h6></div></div>
                <div class="col-md-4 col-6"><div class="minimal-service"><i class="bi bi-building"></i><h6>Company Profile</h6></div></div>
                <div class="col-md-4 col-6"><div class="minimal-service"><i class="bi bi-laptop"></i><h6>Custom Web App</h6></div></div>
            </div>
        </div>
    </section>

    <section class="testi-section" id="testimoni">
        <div class="container">
            <h2 class="fw-bold mb-5 text-center">Apa Kata Klien Kami?</h2>
            <div class="row g-4 text-start">
                <div class="col-md-4" data-aos="fade-up">
                    <div class="testi-card">
                        <div>
                            <div class="stars"><i class="bi bi-star-fill"></i><i class="bi bi-star-fill"></i><i class="bi bi-star-fill"></i><i class="bi bi-star-fill"></i><i class="bi bi-star-fill"></i></div>
                            <p>"Adminnya sangat responsif. Saya pesan landing page untuk produk herbal saya, hasilnya sangat memuaskan dan selesai lebih cepat dari estimasi. Terima kasih BrotherPage!"</p>
                        </div>
                        <div><hr class="opacity-25"><h6>Budi Hartono</h6><small>Owner Herbal Alami</small></div>
                    </div>
                </div>
                <div class="col-md-4" data-aos="fade-up" data-aos-delay="100">
                    <div class="testi-card">
                        <div>
                            <div class="stars"><i class="bi bi-star-fill"></i><i class="bi bi-star-fill"></i><i class="bi bi-star-fill"></i><i class="bi bi-star-fill"></i><i class="bi bi-star-half"></i></div>
                            <p>"Desain web-nya bagus sekali, sesuai dengan branding yang saya mau. Cuma kemarin sempat agak antre balas chat-nya karena mungkin lagi ramai, tapi admin tetap bantu sampai tuntas. Recomended!"</p>
                        </div>
                        <div><hr class="opacity-25"><h6>Siti Aminah</h6><small>Fashion Designer</small></div>
                    </div>
                </div>
                <div class="col-md-4" data-aos="fade-up" data-aos-delay="200">
                    <div class="testi-card">
                        <div>
                            <div class="stars"><i class="bi bi-star-fill"></i><i class="bi bi-star-fill"></i><i class="bi bi-star-fill"></i><i class="bi bi-star-fill"></i><i class="bi bi-star"></i></div>
                            <p>"Hasil kerja rapi dan profesional. Ada sedikit revisi di bagian warna tapi admin langsung eksekusi tanpa ribet. Overall puas dengan layanannya."</p>
                        </div>
                        <div><hr class="opacity-25"><h6>Andi Wijaya</h6><small>Freelancer</small></div>
                    </div>
                </div>
                <div class="col-md-12" data-aos="fade-up">
                    <div class="testi-card">
                        <div>
                            <div class="stars"><i class="bi bi-star-fill"></i><i class="bi bi-star-fill"></i><i class="bi bi-star-fill"></i><i class="bi bi-star-fill"></i><i class="bi bi-star-fill"></i></div>
                            <p>"Awalnya ragu buat web digital untuk toko bangunan saya, tapi setelah konsultasi sama admin BrotherPage, saya jadi paham pentingnya branding digital. Admin sangat sabar membimbing dari nol sampai web online. Sangat membantu UMKM!"</p>
                        </div>
                        <div><hr class="opacity-25"><h6>H. Mulyono</h6><small>Pemilik Toko Sumber Rejeki</small></div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <footer class="py-5 text-center bg-white" id="kontak">
        <div class="container">
            <h2 class="fw-800 mb-4">Mulai Konsultasi Sekarang</h2>
            
            <div class="mb-4">
                <div class="d-flex justify-content-center flex-wrap gap-3">
                    <div class="p-3 border rounded-pill shadow-sm bg-light fw-bold text-dark"><i class="bi bi-whatsapp text-success me-2"></i>0895-4011-00540</div>
                    <div class="p-3 border rounded-pill shadow-sm bg-light fw-bold text-dark"><i class="bi bi-whatsapp text-success me-2"></i>0851-3792-2372</div>
                </div>
            </div>

            <p class="text-muted mb-4">Kami juga melayani diskusi melalui <b>DM Instagram</b> dan <b>TikTok</b>:</p>

            <div class="mb-5">
                <a href="https://wa.me/62895401100540" class="btn btn-success rounded-pill px-4 py-3 m-2 shadow">Hubungi Admin 1</a>
                <a href="https://wa.me/6285137922372" class="btn btn-dark rounded-pill px-4 py-3 m-2 shadow">Hubungi Admin 2</a>
            </div>

            <div class="pt-4 border-top">
                <div class="sosmed-wrapper">
                    <a href="https://instagram.com/brotherr.page" class="sosmed-item"><i class="bi bi-instagram fs-3"></i> <span>brotherr.page</span></a>
                    <a href="https://youtube.com/@brotherr.page" class="sosmed-item"><i class="bi bi-youtube fs-3"></i> <span>brotherr.page</span></a>
                    <a href="https://tiktok.com/@brotherpage.id26" class="sosmed-item"><i class="bi bi-tiktok fs-3"></i> <span>brotherpage.id26</span></a>
                </div>
                <p class="mt-5 small text-muted">&copy; 2024 BrotherPage Agency. Dibuat dengan dedikasi untuk kesuksesan digital Anda.</p>
            </div>
        </div>
    </footer>

    <script src="https://unpkg.com/aos@2.3.1/dist/aos.js"></script>
    <script>AOS.init({ duration: 1000, once: true });</script>
</body>
</html>
