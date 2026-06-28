<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>CV - [ GANTI NAMA CUSTOMER ]</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css" />
    <link rel="stylesheet" href="style.css" />
</head>
<body>

    <!-- DARK MODE TOGGLE -->
    <button class="dark-toggle" id="darkToggle">
        <i class="fas fa-moon"></i> <span id="darkLabel">Gelap</span>
    </button>

    <!-- CONTAINER -->
    <div class="container">

        <!-- HEADER -->
        <header class="header">
            <div class="avatar">
                <!-- GANTI: Link Foto Customer (upload ke ImgBB dulu) -->
                <img src="[ GANTI LINK FOTO ]" alt="Foto [ GANTI NAMA CUSTOMER ]" />
            </div>
            <div class="header-text">
                <!-- GANTI: Nama Customer -->
                <h1>[ GANTI NAMA LENGKAP ]</h1>
                <!-- GANTI: Job Title -->
                <div class="title">[ GANTI POSISI / JOB TITLE ]</div>
                <!-- GANTI: Deskripsi Singkat -->
                <div class="desc">
                    [ GANTI DENGAN DESKRIPSI SINGKAT 3-4 KALIMAT ]
                </div>
                <!-- GANTI: Badge (Lokasi, Umur, Pendidikan) -->
                <div>
                    <span class="badge">[ GANTI KOTA ]</span>
                    <span class="badge">[ GANTI UMUR ] Tahun</span>
                    <span class="badge">[ GANTI PENDIDIKAN TERAKHIR ]</span>
                </div>
                
                <!-- SOSIAL MEDIA & KONTAK -->
                <div class="contact-links">
                    <a href="https://wa.me/[ GANTI NOMOR WA ]" target="_blank" class="btn-sosial wa"><i class="fab fa-whatsapp"></i> WhatsApp</a>
                    <a href="mailto:[ GANTI EMAIL ]" target="_blank" class="btn-sosial email"><i class="fas fa-envelope"></i> Email</a>
                    <a href="[ GANTI LINK LINKEDIN ]" target="_blank" class="btn-sosial linkedin"><i class="fab fa-linkedin-in"></i> LinkedIn</a>
                    <a href="[ GANTI LINK INSTAGRAM ]" target="_blank" class="btn-sosial ig"><i class="fab fa-instagram"></i> Instagram</a>
                    <a href="[ GANTI LINK TIKTOK ]" target="_blank" class="btn-sosial tiktok"><i class="fab fa-tiktok"></i> TikTok</a>
                    <a href="[ GANTI LINK FACEBOOK ]" target="_blank" class="btn-sosial fb"><i class="fab fa-facebook-f"></i> Facebook</a>
                </div>
            </div>
        </header>

        <!-- GRID 2 KOLOM -->
        <div class="grid-2">

            <!-- KOLOM KIRI -->
            <div>

                <!-- SKILL / KEahlian -->
                <div class="card scroll-reveal">
                    <h3><i class="fas fa-tools"></i> Keahlian</h3>
                    <!-- GANTI: Daftar Skill + Persentase (copy-paste & sesuaikan) -->
                    <div class="skill-item">
                        <div class="skill-label"><span>[ GANTI NAMA SKILL 1 ]</span><span>[ GANTI PERSENTASE ]%</span></div>
                        <div class="skill-bar"><div class="fill" style="width:[ GANTI PERSENTASE ]%;"></div></div>
                    </div>
                    <div class="skill-item">
                        <div class="skill-label"><span>[ GANTI NAMA SKILL 2 ]</span><span>[ GANTI PERSENTASE ]%</span></div>
                        <div class="skill-bar"><div class="fill" style="width:[ GANTI PERSENTASE ]%;"></div></div>
                    </div>
                    <div class="skill-item">
                        <div class="skill-label"><span>[ GANTI NAMA SKILL 3 ]</span><span>[ GANTI PERSENTASE ]%</span></div>
                        <div class="skill-bar"><div class="fill" style="width:[ GANTI PERSENTASE ]%;"></div></div>
                    </div>
                    <!-- Tambahin skill sesuai kebutuhan -->
                </div>

                <!-- PENDIDIKAN -->
                <div class="card scroll-reveal">
                    <h3><i class="fas fa-graduation-cap"></i> Pendidikan</h3>
                    <!-- GANTI: Riwayat Pendidikan (mulai dari yang terbaru) -->
                    <div class="timeline-item">
                        <div class="year">[ GANTI TAHUN ]</div>
                        <div class="position">[ GANTI NAMA SEKOLAH ]</div>
                        <div class="company">[ GANTI JURUSAN ]</div>
                    </div>
                    <div class="timeline-item">
                        <div class="year">[ GANTI TAHUN ]</div>
                        <div class="position">[ GANTI NAMA SEKOLAH ]</div>
                    </div>
                    <!-- Tambahin pendidikan sesuai kebutuhan -->
                </div>

                <!-- GALERI UPLOAD (10 KOTAK) -->
                <div class="card scroll-reveal">
                    <h3><i class="fas fa-images"></i> Galeri Dokumen</h3>
                    <p style="font-size:0.85rem;color:var(--text-secondary);margin-bottom:10px;">
                        Klik kotak untuk upload ijazah, sertifikat, atau dokumen pendukung.
                    </p>
                    <div class="gallery-grid" id="galleryGrid">
                        <!-- 10 Slot Upload (udah jadi, ga perlu diubah) -->
                        <div class="item" data-index="0"><i class="fas fa-plus"></i><input type="file" accept="image/*" class="galleryInput" /><button class="remove" data-index="0">×</button></div>
                        <div class="item" data-index="1"><i class="fas fa-plus"></i><input type="file" accept="image/*" class="galleryInput" /><button class="remove" data-index="1">×</button></div>
                        <div class="item" data-index="2"><i class="fas fa-plus"></i><input type="file" accept="image/*" class="galleryInput" /><button class="remove" data-index="2">×</button></div>
                        <div class="item" data-index="3"><i class="fas fa-plus"></i><input type="file" accept="image/*" class="galleryInput" /><button class="remove" data-index="3">×</button></div>
                        <div class="item" data-index="4"><i class="fas fa-plus"></i><input type="file" accept="image/*" class="galleryInput" /><button class="remove" data-index="4">×</button></div>
                        <div class="item" data-index="5"><i class="fas fa-plus"></i><input type="file" accept="image/*" class="galleryInput" /><button class="remove" data-index="5">×</button></div>
                        <div class="item" data-index="6"><i class="fas fa-plus"></i><input type="file" accept="image/*" class="galleryInput" /><button class="remove" data-index="6">×</button></div>
                        <div class="item" data-index="7"><i class="fas fa-plus"></i><input type="file" accept="image/*" class="galleryInput" /><button class="remove" data-index="7">×</button></div>
                        <div class="item" data-index="8"><i class="fas fa-plus"></i><input type="file" accept="image/*" class="galleryInput" /><button class="remove" data-index="8">×</button></div>
                        <div class="item" data-index="9"><i class="fas fa-plus"></i><input type="file" accept="image/*" class="galleryInput" /><button class="remove" data-index="9">×</button></div>
                    </div>
                </div>
            </div>

            <!-- KOLOM KANAN -->
            <div>

                <!-- TENTANG SAYA -->
                <div class="card scroll-reveal">
                    <h3><i class="fas fa-user"></i> Tentang Saya</h3>
                    <!-- GANTI: Paragraf tentang customer -->
                    <p style="line-height:1.7;color:var(--text-secondary);">
                        [ GANTI DENGAN PARAGRAF TENTANG DIRI (3-4 KALIMAT) ]
                    </p>
                </div>

                <!-- PENGALAMAN KERJA -->
                <div class="card scroll-reveal">
                    <h3><i class="fas fa-briefcase"></i> Pengalaman Kerja</h3>
                    <!-- GANTI: Riwayat Pekerjaan (urut dari terbaru) -->
                    <div class="timeline-item">
                        <div class="year">[ GANTI TAHUN ]</div>
                        <div class="position">[ GANTI POSISI ]</div>
                        <div class="company">[ GANTI NAMA PERUSAHAAN ]</div>
                    </div>
                    <div class="timeline-item">
                        <div class="year">[ GANTI TAHUN ]</div>
                        <div class="position">[ GANTI POSISI ]</div>
                        <div class="company">[ GANTI NAMA PERUSAHAAN ]</div>
                    </div>
                    <!-- Tambahin pengalaman sesuai kebutuhan -->
                </div>

                <!-- STATISTIK -->
                <div class="card scroll-reveal">
                    <h3><i class="fas fa-chart-simple"></i> Statistik</h3>
                    <div class="stat-grid">
                        <div class="stat-item"><div class="number">[ GANTI ANGKA ]</div><div class="label">[ GANTI LABEL ]</div></div>
                        <div class="stat-item"><div class="number">[ GANTI ANGKA ]</div><div class="label">[ GANTI LABEL ]</div></div>
                        <div class="stat-item"><div class="number">[ GANTI ANGKA ]</div><div class="label">[ GANTI LABEL ]</div></div>
                        <div class="stat-item"><div class="number">[ GANTI ANGKA ]</div><div class="label">[ GANTI LABEL ]</div></div>
                    </div>
                </div>

                <!-- FAQ -->
                <div class="card scroll-reveal">
                    <h3><i class="fas fa-circle-question"></i> FAQ</h3>
                    <!-- GANTI: Pertanyaan & Jawaban -->
                    <div class="faq-item">
                        <div class="q" onclick="toggleFaq(this)">
                            <span>[ GANTI PERTANYAAN 1 ]</span>
                            <i class="fas fa-chevron-down"></i>
                        </div>
                        <div class="a">[ GANTI JAWABAN 1 ]</div>
                    </div>
                    <div class="faq-item">
                        <div class="q" onclick="toggleFaq(this)">
                            <span>[ GANTI PERTANYAAN 2 ]</span>
                            <i class="fas fa-chevron-down"></i>
                        </div>
                        <div class="a">[ GANTI JAWABAN 2 ]</div>
                    </div>
                    <div class="faq-item">
                        <div class="q" onclick="toggleFaq(this)">
                            <span>[ GANTI PERTANYAAN 3 ]</span>
                            <i class="fas fa-chevron-down"></i>
                        </div>
                        <div class="a">[ GANTI JAWABAN 3 ]</div>
                    </div>
                </div>

                <!-- AKSI CEPAT -->
                <div class="card scroll-reveal text-center">
                    <h3 style="justify-content:center;"><i class="fas fa-paperclip"></i> Aksi Cepat</h3>
                    <button class="btn-gold" id="downloadPDF"><i class="fas fa-file-pdf"></i> Download CV</button>
                    <br><br>
                    <a href="https://wa.me/[ GANTI NOMOR WA ]" target="_blank" class="btn-gold" style="background:#25d366;text-decoration:none;">
                        <i class="fab fa-whatsapp"></i> Hubungi via WA
                    </a>
                </div>
            </div>
        </div>

        <!-- FOOTER -->
        <div class="footer">
            © 2026 [ GANTI NAMA CUSTOMER ] — CV Profesional
        </div>
    </div>

    <script src="script.js"></script>
</body>
</html>
