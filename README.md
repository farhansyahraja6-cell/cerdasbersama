# cerdasbersama
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>CerdasBersama — Belajar Seperti Punya Teman</title>
<link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;600;800&display=swap" rel="stylesheet">
<style>
:root{
  --bg:#0e1020;
  --panel:#171a2e;
  --panel2:#1f2340;
  --text:#eef1ff;
  --muted:#a8b0d6;
  --violet:#8b5cf6;
  --pink:#ec4899;
  --cyan:#22d3ee;
  --green:#34d399;
  --yellow:#fbbf24;
  --radius:20px;
}
*{box-sizing:border-box;margin:0;padding:0}
body{
  font-family:"Plus Jakarta Sans",system-ui,sans-serif;
  background:
    radial-gradient(900px 500px at 10% -10%,rgba(139,92,246,.35),transparent),
    radial-gradient(800px 500px at 100% 0%,rgba(34,211,238,.22),transparent),
    radial-gradient(700px 500px at 50% 120%,rgba(236,72,153,.20),transparent),
    var(--bg);
  color:var(--text);
  min-height:100vh;
}
header{
  position:sticky;top:0;z-index:20;
  backdrop-filter:blur(18px);
  background:rgba(14,16,32,.72);
  border-bottom:1px solid rgba(255,255,255,.08);
}
.nav{
  max-width:1180px;margin:auto;padding:16px 22px;
  display:flex;align-items:center;justify-content:space-between;gap:16px;
}
.brand{display:flex;align-items:center;gap:12px;font-weight:800;font-size:20px}
.logo{
  width:42px;height:42px;border-radius:14px;display:grid;place-items:center;
  background:linear-gradient(135deg,var(--violet),var(--pink));
  box-shadow:0 8px 24px rgba(139,92,246,.35);
}
.menu{display:flex;gap:8px;flex-wrap:wrap}
.menu button{
  background:transparent;border:1px solid rgba(255,255,255,.12);
  color:var(--muted);padding:9px 14px;border-radius:999px;
  font-weight:600;cursor:pointer;transition:.2s;
}
.menu button:hover,.menu button.active{
  color:#fff;border-color:transparent;
  background:linear-gradient(135deg,rgba(139,92,246,.8),rgba(236,72,153,.8));
}
main{max-width:1180px;margin:auto;padding:28px 22px 70px}
.hero{
  padding:44px;border-radius:28px;position:relative;overflow:hidden;
  background:linear-gradient(135deg,rgba(139,92,246,.25),rgba(34,211,238,.15));
  border:1px solid rgba(255,255,255,.10);
}
.hero h1{font-size:clamp(30px,5vw,52px);line-height:1.1;max-width:760px}
.hero p{color:var(--muted);max-width:640px;margin-top:14px;font-size:17px}
.cta{display:flex;gap:12px;flex-wrap:wrap;margin-top:24px}
.btn{
  border:none;cursor:pointer;padding:14px 22px;border-radius:999px;
  font-weight:700;font-size:15px;color:#fff;transition:.2s;
}
.btn-primary{background:linear-gradient(135deg,var(--violet),var(--pink));box-shadow:0 10px 30px rgba(236,72,153,.25)}
.btn-ghost{background:rgba(255,255,255,.08);border:1px solid rgba(255,255,255,.15)}
.btn:hover{transform:translateY(-2px)}
.stats{display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));gap:14px;margin-top:30px}
.stat{background:rgba(255,255,255,.06);border:1px solid rgba(255,255,255,.10);padding:18px;border-radius:18px}
.stat b{font-size:26px;display:block}
.stat span{color:var(--muted);font-size:13px}
.section{margin-top:44px}
.section-head{display:flex;align-items:end;justify-content:space-between;gap:14px;margin-bottom:18px}
.section-head h2{font-size:clamp(22px,3vw,32px)}
.section-head p{color:var(--muted);font-size:14px}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(250px,1fr));gap:16px}
.card{
  background:linear-gradient(160deg,var(--panel),var(--panel2));
  border:1px solid rgba(255,255,255,.08);
  border-radius:var(--radius);padding:22px;transition:.25s;cursor:pointer;
}
.card:hover{transform:translateY(-5px);border-color:rgba(139,92,246,.55)}
.card h3{margin:12px 0 8px;font-size:19px}
.card p{color:var(--muted);font-size:14px;line-height:1.55}
.tag{
  display:inline-block;padding:6px 11px;border-radius:999px;font-size:12px;font-weight:700;
}
.tag.violet{background:rgba(139,92,246,.18);color:#c4b5fd}
.tag.cyan{background:rgba(34,211,238,.15);color:#67e8f9}
.tag.green{background:rgba(52,211,153,.15);color:#6ee7b7}
.tag.pink{background:rgba(236,72,153,.16);color:#f9a8d4}
.tag.yellow{background:rgba(251,191,36,.16);color:#fcd34d}
.layout{display:grid;grid-template-columns:1.1fr .9fr;gap:18px;margin-top:18px}
@media(max-width:900px){.layout{grid-template-columns:1fr}}
.panel{
  background:linear-gradient(160deg,var(--panel),var(--panel2));
  border:1px solid rgba(255,255,255,.08);border-radius:var(--radius);padding:22px;
}
select,input,textarea{
  width:100%;background:rgba(255,255,255,.06);border:1px solid rgba(255,255,255,.12);
  color:var(--text);padding:13px 14px;border-radius:14px;font:inherit;outline:none;
}
select:focus,input:focus,textarea:focus{border-color:var(--violet)}
label{font-size:13px;color:var(--muted);font-weight:600;display:block;margin:14px 0 7px}
.chat{
  height:380px;overflow-y:auto;display:flex;flex-direction:column;gap:12px;padding:6px 2px;
}
.msg{max-width:86%;padding:13px 16px;border-radius:18px;line-height:1.55;font-size:14.5px}
.bot{background:rgba(139,92,246,.16);border:1px solid rgba(139,92,246,.28);align-self:flex-start}
.user{background:linear-gradient(135deg,var(--violet),var(--pink));align-self:flex-end}
.chat-input{display:flex;gap:10px;margin-top:14px}
.chat-input input{flex:1}
.quiz-option{
  width:100%;text-align:left;margin-top:10px;padding:14px;border-radius:14px;
  background:rgba(255,255,255,.05);border:1px solid rgba(255,255,255,.12);
  color:var(--text);cursor:pointer;font:inherit;transition:.2s;
}
.quiz-option:hover{border-color:var(--cyan)}
.quiz-option.correct{background:rgba(52,211,153,.18);border-color:var(--green)}
.quiz-option.wrong{background:rgba(248,113,113,.16);border-color:#f87171}
.explain{
  margin-top:14px;padding:14px;border-radius:14px;font-size:14px;line-height:1.55;
  background:rgba(34,211,238,.10);border:1px solid rgba(34,211,238,.25);display:none;
}
.hidden{display:none!important}
footer{
  border-top:1px solid rgba(255,255,255,.08);padding:26px;text-align:center;color:var(--muted);font-size:13px;
}
</style>
</head>
<body>

<header>
  <div class="nav">
    <div class="brand">
      <div class="logo">✦</div>
      CerdasBersama
    </div>
    <nav class="menu">
      <button class="active" data-page="beranda">Beranda</button>
      <button data-page="pelajaran">Pelajaran</button>
      <button data-page="latihan">Latihan</button>
      <button data-page="teman">Teman Belajar</button>
    </nav>
  </div>
</header>

<main>
<section id="beranda">
  <div class="hero">
    <span class="tag violet">Belajar tanpa takut salah</span>
    <h1>Belajar semua pelajaran, dari jenjang kecil hingga tertua.</h1>
    <p>CerdasBersama membantumu memahami pelajaran sekolah, keterampilan hidup, dan ilmu praktis. Kamu bisa belajar teori, berlatih soal, melihat pembahasan, serta berbicara dengan teman belajar yang mendampingi.</p>
    <div class="cta">
      <button class="btn btn-primary" onclick="goTo('pelajaran')">Mulai Belajar</button>
      <button class="btn btn-ghost" onclick="goTo('latihan')">Coba Latihan Soal</button>
    </div>
    <div class="stats">
      <div class="stat"><b>SD–SMA</b><span>Jenjang pelajaran</span></div>
      <div class="stat"><b>12+</b><span>Mata pelajaran</span></div>
      <div class="stat"><b>Teori & Praktik</b><span>Cara belajar</span></div>
      <div class="stat"><b>24 Jam</b><span>Teman belajar siap</span></div>
    </div>
  </div>

  <div class="section">
    <div class="section-head">
      <div><h2>Kenapa berbeda?</h2><p>Dibuat agar belajar terasa dekat, jelas, dan tidak menakutkan.</p></div>
    </div>
    <div class="grid">
      <div class="card"><span class="tag violet">Untuk Semua Usia</span><h3>Belajar Bertahap</h3><p>Materi disusun dari jenjang SD hingga SMA, dengan bahasa yang sederhana dan contoh yang mudah dipahami.</p></div>
      <div class="card"><span class="tag cyan">Teori + Praktik</span><h3>Belajar Langsung</h3><p>Tidak hanya membaca teori. Kamu juga mengerjakan latihan, melihat pembahasan, dan memahami langkah penyelesaiannya.</p></div>
      <div class="card"><span class="tag green">Teman Belajar</span><h3>Mendampingi, Bukan Menghakimi</h3><p>Kamu dapat bertanya kapan saja. Teman belajar membantu menjelaskan ulang dengan kalimat yang lebih sederhana.</p></div>
      <div class="card"><span class="tag pink">Lebih dari Sekolah</span><h3>Ilmu Kehidupan</h3><p>Belajar keuangan pribadi, komunikasi, keterampilan digital, kesehatan, kreativitas, dan persiapan masa depan.</p></div>
    </div>
  </div>
</section>

<section id="pelajaran" class="hidden">
  <div class="section-head">
    <div><h2>Pilih Pelajaran</h2><p>Pilih jenjang dan mata pelajaran yang ingin kamu pelajari.</p></div>
  </div>

  <div class="panel">
    <label>Jenjang</label>
    <select id="jenjang" onchange="tampilkanPelajaran()">
      <option value="sd">SD / Madrasah Ibtidaiyah</option>
      <option value="smp">SMP / MTs</option>
      <option value="sma">SMA / SMK / MA</option>
      <option value="umum">Keterampilan & Ilmu Kehidupan</option>
    </select>

    <div id="daftarPelajaran" class="grid" style="margin-top:20px"></div>
  </div>

  <div id="detailPelajaran" class="panel hidden" style="margin-top:18px">
    <span class="tag violet" id="badgePelajaran"></span>
    <h2 id="judulPelajaran" style="margin-top:12px"></h2>
    <p id="deskripsiPelajaran" style="color:var(--muted);margin-top:10px"></p>
    <div id="materiPelajaran" style="margin-top:18px"></div>
  </div>
</section>

<section id="latihan" class="hidden">
  <div class="section-head">
    <div><h2>Latihan Soal</h2><p>Pilih mata pelajaran, kerjakan soal, lalu lihat pembahasan langkah demi langkah.</p></div>
  </div>

  <div class="layout">
    <div class="panel">
      <label>Mata Pelajaran</label>
      <select id="mapelLatihan" onchange="muatSoal()">
        <option value="matematika">Matematika</option>
        <option value="bahasa">Bahasa Indonesia</option>
        <option value="ipa">IPA / Sains</option>
        <option value="ips">IPS / Sosial</option>
        <option value="inggris">Bahasa Inggris</option>
      </select>

      <div id="soalArea" style="margin-top:20px"></div>
      <button class="btn btn-primary" style="margin-top:16px" onclick="soalBerikutnya()">Soal Berikutnya</button>
    </div>

    <div class="panel">
      <h3>Skor Belajarmu</h3>
      <p style="color:var(--muted);font-size:14px;margin-top:8px">Jawaban benar membantumu naik level. Salah bukan kegagalan, melainkan petunjuk untuk belajar lagi.</p>
      <div class="stats" style="margin-top:18px">
        <div class="stat"><b id="skorBenar">0</b><span>Benar</span></div>
        <div class="stat"><b id="skorSalah">0</b><span>Perlu latihan</span></div>
      </div>
      <div class="explain" id="pembahasan"></div>
    </div>
  </div>
</section>

<section id="teman" class="hidden">
  <div class="section-head">
    <div><h2>Teman Belajar</h2><p>Tanyakan pelajaran, ceritakan kesulitan, atau minta penjelasan ulang.</p></div>
  </div>

  <div class="panel">
    <div class="chat" id="chat"></div>
    <div class="chat-input">
      <input id="pesanUser" placeholder="Contoh: Aku tidak paham pecahan, tolong jelaskan pelan-pelan" onkeydown="if(event.key==='Enter') kirimPesan()">
      <button class="btn btn-primary" onclick="kirimPesan()">Kirim</button>
    </div>
  </div>
</section>
</main>

<footer>
  CerdasBersama — belajar dengan tenang, bertanya tanpa malu, dan tumbuh setiap hari.
</footer>

<script>
const dataPelajaran = {
  sd:[
    {nama:"Matematika",warna:"violet",deskripsi:"Berhitung, pecahan, bangun datar, pengukuran, dan soal cerita.",materi:["Penjumlahan dan pengurangan","Perkalian dan pembagian","Pecahan sederhana","Bangun datar dan bangun ruang","Pengukuran panjang, berat, dan waktu"]},
    {nama:"Bahasa Indonesia",warna:"cyan",deskripsi:"Membaca, menulis, memahami cerita, dan menyampaikan ide dengan jelas.",materi:["Membaca pemahaman","Menulis kalimat dan paragraf","Sinonim dan antonim","Mengenal jenis teks","Menyusun cerita sederhana"]},
    {nama:"IPA",warna:"green",deskripsi:"Mengenal alam, makhluk hidup, energi, dan benda di sekitar kita.",materi:["Makhluk hidup dan lingkungan","Tumbuhan dan hewan","Air, udara, dan cuaca","Energi dan perubahannya","Tubuh manusia"]},
    {nama:"IPS",warna:"pink",deskripsi:"Mengenal keluarga, sekolah, lingkungan, peta, dan kehidupan bermasyarakat.",materi:["Keluarga dan masyarakat","Peta dan arah mata angin","Lingkungan sekitar","Kerja sama dan gotong royong","Kebutuhan manusia"]},
    {nama:"Pendidikan Agama",warna:"yellow",deskripsi:"Belajar nilai kebaikan, ibadah, akhlak, dan menghargai sesama.",materi:["Nilai kebaikan","Ibadah dan akhlak","Menghormati orang tua","Kejujuran dan tanggung jawab","Menghargai perbedaan"]}
  ],
  smp:[
    {nama:"Matematika",warna:"violet",deskripsi:"Aljabar, persamaan, geometri, statistika, dan bilangan.",materi:["Bilangan bulat dan pecahan","Aljabar dasar","Persamaan linear","Bangun datar dan teorema Pythagoras","Statistika dan peluang"]},
    {nama:"IPA",warna:"cyan",deskripsi:"Fisika, biologi, dan kimia dasar melalui konsep serta percobaan sederhana.",materi:["Sel dan organ tubuh","Gaya, gerak, dan energi","Zat dan perubahannya","Ekosistem dan lingkungan","Listrik dan magnet"]},
    {nama:"Bahasa Indonesia",warna:"green",deskripsi:"Memahami teks, menulis argumentasi, dan berkomunikasi secara efektif.",materi:["Teks deskripsi dan narasi","Ide pokok dan simpulan","Teks eksposisi","Puisi dan majas","Menulis surat dan laporan"]},
    {nama:"IPS",warna:"pink",deskripsi:"Sejarah, geografi, ekonomi, dan kehidupan sosial masyarakat.",materi:["Peta dan wilayah","Interaksi sosial","Kegiatan ekonomi","Sejarah Indonesia","Perubahan sosial"]},
    {nama:"Informatika",warna:"yellow",deskripsi:"Berpikir komputasional, algoritma, data, dan penggunaan teknologi secara bijak.",materi:["Algoritma dan flowchart","Pemrograman dasar","Data dan spreadsheet","Keamanan digital","Etika teknologi"]}
  ],
  sma:[
    {nama:"Matematika Tingkat Lanjut",warna:"violet",deskripsi:"Fungsi, trigonometri, limit, turunan, integral, dan statistika.",materi:["Fungsi dan grafik","Trigonometri","Barisan dan deret","Limit dan turunan","Integral dan penerapannya"]},
    {nama:"Fisika",warna:"cyan",deskripsi:"Memahami gerak, energi, gelombang, listrik, dan fenomena alam.",materi:["Kinematika dan dinamika","Usaha dan energi","Gelombang dan optika","Listrik dan magnet","Termodynamika"]},
    {nama:"Kimia",warna:"green",deskripsi:"Struktur atom, reaksi kimia, stoikiometri, dan senyawa.",materi:["Struktur atom","Ikatan kimia","Stoikiometri","Reaksi redoks","Kimia organik dasar"]},
    {nama:"Biologi",warna:"pink",deskripsi:"Sel, genetika, ekosistem, evolusi, dan tubuh manusia.",materi:["Sel dan organel","Sistem tubuh manusia","Genetika dan DNA","Ekosistem","Bioteknologi"]},
    {nama:"Ekonomi",warna:"yellow",deskripsi:"Kebutuhan, pasar, produksi, keuangan, dan pembangunan ekonomi.",materi:["Kelangkaan dan pilihan","Permintaan dan penawaran","Pasar dan harga","Kebijakan fiskal dan moneter","Pembangunan ekonomi"]}
  ],
  umum:[
    {nama:"Keuangan Pribadi",warna:"violet",deskripsi:"Mengatur uang, menabung, membuat anggaran, dan menghindari utang berbahaya.",materi:["Membuat anggaran bulanan","Kebutuhan versus keinginan","Menabung dan dana darurat","Mengenal utang dan bunga","Menentukan tujuan keuangan"]},
    {nama:"Komunikasi",warna:"cyan",deskripsi:"Berbicara jelas, mendengarkan, menegosiasi, dan membangun hubungan sehat.",materi:["Mendengarkan aktif","Menyampaikan pendapat","Mengelola konflik","Bahasa tubuh","Komunikasi di media sosial"]},
    {nama:"Keterampilan Digital",warna:"green",deskripsi:"Menggunakan komputer, internet, dokumen, dan keamanan akun dengan aman.",materi:["Mengelola kata sandi","Mengenali penipuan online","Membuat dokumen dan presentasi","Mencari informasi kredibel","Etika bermedia sosial"]},
    {nama:"Kesehatan & Mental",warna:"pink",deskripsi:"Merawat tubuh, tidur, emosi, stres, dan hubungan sosial.",materi:["Tidur dan nutrisi","Mengenali stres","Mengelola emosi","Membangun kebiasaan baik","Kapan meminta bantuan"]},
    {nama:"Kreativitas & Karier",warna:"yellow",deskripsi:"Menemukan minat, membuat proyek, berpikir kritis, dan menyiapkan masa depan.",materi:["Mengenal minat dan kekuatan","Berpikir kritis","Menyusun rencana belajar","Membuat portofolio","Persiapan kerja atau kuliah"]}
  ]
};

const soal = {
  matematika:[
    {t:"Jika 3x + 6 = 18, berapa nilai x?",o:["2","4","6","8"],j:1,p:"Kurangi kedua ruas dengan 6: 3x = 12. Lalu bagi dengan 3, sehingga x = 4."},
    {t:"Berapa hasil dari 25% dari 80?",o:["16","18","20","25"],j:2,p:"25% berarti seperempat. Jadi 80 : 4 = 20."},
    {t:"Luas persegi panjang dengan panjang 12 cm dan lebar 5 cm adalah…",o:["34 cm²","60 cm²","70 cm²","120 cm²"],j:1,p:"Luas persegi panjang = panjang × lebar = 12 × 5 = 60 cm²."}
  ],
  bahasa:[
    {t:"Ide pokok adalah…",o:["Kalimat penutup","Gagasan utama teks","Kalimat tanya","Judul tulisan"],j:1,p:"Ide pokok adalah gagasan utama yang menjadi inti sebuah paragraf atau teks."},
    {t:"Kata 'gembira' memiliki makna paling dekat dengan…",o:["Sedih","Marah","Senang","Takut"],j:2,p:"Gembira berarti merasa senang atau bahagia."},
    {t:"Teks yang bertujuan meyakinkan pembaca disebut teks…",o:["Narasi","Deskripsi","Persuasi","Laporan"],j:2,p:"Teks persuasi bertujuan membujuk atau meyakinkan pembaca."}
  ],
  ipa:[
    {t:"Bagian sel tumbuhan yang berfungsi melakukan fotosintesis adalah…",o:["Nukleus","Kloroplas","Dinding sel","Ribosom"],j:1,p:"Kloroplas mengandung klorofil yang menangkap energi cahaya untuk fotosintesis."},
    {t:"Satuan gaya dalam SI adalah…",o:["Joule","Watt","Newton","Pascal"],j:2,p:"Gaya diukur dalam newton (N)."},
    {t:"Peristiwa air berubah menjadi uap disebut…",o:["Mencair","Membeku","Menguap","Menyublim"],j:2,p:"Menguap adalah perubahan wujud cair menjadi gas."}
  ],
  ips:[
    {t:"Kegiatan memproduksi barang atau jasa disebut…",o:["Konsumsi","Distribusi","Produksi","Promosi"],j:2,p:"Produksi adalah kegiatan menghasilkan barang atau jasa."},
    {t:"Barat, timur, utara, dan selatan disebut…",o:["Skala","Arah mata angin","Legenda","Garis lintang"],j:1,p:"Arah mata angin membantu menentukan letak suatu tempat pada peta."},
    {t:"Gotong royong mencerminkan nilai…",o:["Individualisme","Kerja sama","Kompetisi","Konflik"],j:1,p:"Gotong royong adalah kerja sama untuk mencapai tujuan bersama."}
  ],
  inggris:[
    {t:"Choose the correct sentence:",o:["She go to school.","She goes to school.","She going school.","She gone school."],j:1,p:"Subjek 'she' memakai bentuk verb 'goes' dalam simple present tense."},
    {t:"'Library' means…",o:["Rumah sakit","Perpustakaan","Pasar","Bandara"],j:1,p:"Library berarti perpustakaan."},
    {t:"What is the opposite of 'difficult'?",o:["Hard","Easy","Strong","Fast"],j:1,p:"Opposite of difficult adalah easy."}
  ]
};

let soalIndex=0, benar=0, salah=0, soalAktif=null;

function goTo(page){
  document.querySelectorAll("main > section").forEach(s=>s.classList.add("hidden"));
  document.getElementById(page).classList.remove("hidden");
  document.querySelectorAll(".menu button").forEach(b=>b.classList.remove("active"));
  document.querySelector(`[data-page="${page}"]`).classList.add("active");
  window.scrollTo({top:0,behavior:"smooth"});
}

document.querySelectorAll(".menu button").forEach(b=>{
  b.addEventListener("click",()=>goTo(b.dataset.page));
});

function tampilkanPelajaran(){
  const jenjang=document.getElementById("jenjang").value;
  const daftar=dataPelajaran[jenjang];
  const wadah=document.getElementById("daftarPelajaran");
  document.getElementById("detailPelajaran").classList.add("hidden");
  wadah.innerHTML=daftar.map((p,i)=>`
    <div class="card" onclick="bukaPelajaran('${jenjang}',${i})">
      <span class="tag ${p.warna}">${jenjang.toUpperCase()}</span>
      <h3>${p.nama}</h3>
      <p>${p.deskripsi}</p>
    </div>`).join("");
}

function bukaPelajaran(jenjang,index){
  const p=dataPelajaran[