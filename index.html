<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#111b21">
<meta name="apple-mobile-web-app-capable" content="yes">
<link rel="manifest" href="./manifest.json">
<link rel="icon" href="./icon.svg" type="image/svg+xml">
<title>Cari & Stok Asistanı</title>
<style>
  :root { --bg:#0b141a; --panel:#111b21; --card:#202c33; --green:#00a884; --bubble:#005c4b; --text:#e9edef; --muted:#8696a0; --warn:#f59e0b; --err:#f87171; }
  * { box-sizing:border-box; font-family:system-ui,-apple-system,Segoe UI,Roboto,sans-serif; }
  body { margin:0; background:var(--bg); color:var(--text); display:flex; flex-direction:column; height:100dvh; overflow:hidden; }
  header { background:var(--panel); padding:10px 14px; display:flex; justify-content:space-between; align-items:center; border-bottom:1px solid #222d34; gap:8px; }
  header h1 { margin:0; font-size:15px; }
  .kimlik-rozet { font-size:12px; color:var(--green); background:#182229; padding:3px 8px; border-radius:12px; }
  .btn-sm { background:var(--card); color:var(--text); border:0; padding:6px 10px; border-radius:8px; font-size:13px; cursor:pointer; }
  .komutlar { display:flex; gap:6px; padding:8px 10px; background:var(--panel); overflow-x:auto; border-bottom:1px solid #222d34; }
  .komutlar::-webkit-scrollbar { display:none; }
  .komutlar button { flex:0 0 auto; background:var(--card); color:var(--text); border:1px solid #2a3942; padding:7px 12px; border-radius:18px; font-size:13px; cursor:pointer; }
  .komutlar button:active { background:var(--green); color:#000; }
  .gizli { display:none !important; }
  #akis { flex:1; overflow-y:auto; padding:12px; display:flex; flex-direction:column; gap:10px; }
  .balon { max-width:94%; padding:10px 12px; border-radius:10px; font-size:14px; line-height:1.45; word-break:break-word; }
  .balon.bot { background:var(--card); align-self:flex-start; border-top-left-radius:2px; }
  .balon.ben { background:var(--bubble); align-self:flex-end; border-top-right-radius:2px; }
  .balon-metin, .sonuc-metni, .ozet { white-space:pre-wrap; word-break:break-word; }
  .zaman { display:block; font-size:11px; color:var(--muted); margin-top:4px; text-align:right; }
  .balon-alt { display:flex; gap:6px; margin-top:8px; padding-top:6px; border-top:1px solid #2a3942; flex-wrap:wrap; }
  .wp-paylas { background:#25D366; color:#000; font-weight:600; text-decoration:none; padding:5px 10px; border-radius:8px; font-size:12px; display:inline-flex; align-items:center; gap:4px; }
  .kopyala-btn { background:#2a3942; color:var(--text); border:0; padding:5px 10px; border-radius:8px; font-size:12px; cursor:pointer; }
  .onizleme { background:#182229; border:1px solid var(--green); border-radius:10px; padding:10px; margin-top:6px; }
  .onizleme .aksiyon { display:flex; gap:8px; margin-top:10px; flex-wrap:wrap; }
  .onay { background:var(--green); color:#000; font-weight:600; border:0; padding:8px 14px; border-radius:8px; cursor:pointer; flex:1; min-width:110px; }
  .iptal { background:#3b4a54; color:var(--text); border:0; padding:8px 14px; border-radius:8px; cursor:pointer; }
  button:disabled { opacity:.55; cursor:default; }
  .kart-durum { margin-top:8px; font-size:12.5px; color:var(--muted); white-space:pre-wrap; }
  .kart-durum.hata { color:var(--err); }
  footer { background:var(--panel); padding:8px 10px; display:flex; gap:8px; align-items:flex-end; border-top:1px solid #222d34; }
  textarea { flex:1; background:var(--card); color:var(--text); border:0; border-radius:12px; padding:10px 12px; font-size:14px; resize:none; min-height:44px; max-height:130px; outline:none; }
  #gonder { background:var(--green); color:#000; border:0; border-radius:50%; width:44px; height:44px; font-weight:bold; font-size:18px; cursor:pointer; flex-shrink:0; }
  .modal { position:fixed; inset:0; background:rgba(0,0,0,.78); display:none; align-items:center; justify-content:center; padding:16px; z-index:50; }
  .modal.acik { display:flex; }
  .modal-ic { background:var(--panel); padding:18px; border-radius:12px; width:100%; max-width:390px; display:flex; flex-direction:column; gap:10px; max-height:92dvh; overflow-y:auto; }
  .modal-ic label { font-size:12px; color:var(--muted); }
  .modal-ic input { background:var(--card); color:var(--text); border:1px solid #2a3942; padding:10px; border-radius:8px; font-size:14px; width:100%; }
  .hata-metni { color:var(--err); font-size:12.5px; white-space:pre-wrap; }
  .hata-metni:empty { display:none; }
  .ipucu { font-size:11.5px; color:var(--muted); line-height:1.4; }
  .baglanti-sil { background:none; border:0; color:var(--muted); text-decoration:underline; font-size:12px; cursor:pointer; padding:4px; align-self:flex-start; }
  .gecmis-filtre { display:flex; gap:6px; padding:6px 10px; background:#0f181d; overflow-x:auto; border-bottom:1px solid #222d34; align-items:center; }
  .gecmis-filtre::-webkit-scrollbar { display:none; }
  .gecmis-filtre button { flex:0 0 auto; background:transparent; color:var(--muted); border:1px solid #2a3942; padding:4px 10px; border-radius:14px; font-size:12px; cursor:pointer; }
  .gecmis-filtre button.aktif { background:var(--green); color:#000; border-color:var(--green); font-weight:600; }
  #gecmisKapsayici { display:flex; flex-direction:column; gap:8px; }
  .gecmis-ust { display:flex; flex-direction:column; align-items:center; gap:6px; margin-bottom:2px; }
  .gecmis-bilgi { font-size:11px; color:var(--muted); text-align:center; }
  .gecmis-bilgi.hata { color:var(--err); }
  .eski-yukle-btn { background:#182229; color:var(--green); border:1px solid #2a3942; padding:6px 14px; border-radius:16px; font-size:12px; font-weight:600; cursor:pointer; }
  .eski-yukle-btn:disabled { opacity:0.55; cursor:default; }
  .tarih-ayrac { align-self:center; background:#182229; color:var(--muted); font-size:11px; padding:3px 10px; border-radius:10px; margin:4px 0; border:1px solid #222d34; }
  .gonderen-etiket { font-size:11px; font-weight:700; margin-bottom:3px; display:block; }
  .gecmis-kanit { margin-top:6px; padding:6px 8px; background:rgba(0,0,0,0.22); border-left:3px solid var(--green); border-radius:6px; font-size:12.5px; color:#d9fdd3; white-space:pre-wrap; }
  .gecmis-kanit-ust { font-size:10.5px; color:#25D366; font-weight:600; margin-bottom:2px; display:block; }
  a.gecmis-kanit-ust { text-decoration:underline; text-underline-offset:2px; cursor:pointer; width:fit-content; }
  a.gecmis-kanit-ust:active { color:#9ff0cb; }
  .satir-link { background:#182229; color:#25D366; border:1px solid #2a3942; padding:5px 10px; border-radius:8px; font-size:12px; text-decoration:none; display:inline-flex; align-items:center; gap:4px; }
</style>
</head>
<body>

<header>
  <div style="display:flex;align-items:center;gap:8px;">
    <h1>📦 Cari & Stok</h1>
    <span id="kimlikRozet" class="kimlik-rozet gizli"></span>
  </div>
  <div style="display:flex;gap:6px;align-items:center;">
    <button class="btn-sm" id="yenileBtn" type="button" title="Geçmişi yenile" aria-label="Geçmişi yenile">🔄</button>
    <button class="btn-sm" id="ayarBtn" type="button">⚙️ Ayarlar</button>
  </div>
</header>

<div class="komutlar" id="komutCubugu">
  <button type="button" data-cmd="cari">💰 Cari</button>
  <button type="button" data-cmd="halisaha">🏟️ Halı Saha</button>
  <button type="button" data-cmd="cimento">🧱 Çimento</button>
  <button type="button" data-cmd="stok">📦 Stok</button>
  <button type="button" data-cmd="rapor">📋 Rapor</button>
  <button type="button" data-cmd="kayitlar">📜 Kayıtlar</button>
  <button type="button" data-cmd="zfoto">📷 Z Foto</button>
  <button type="button" data-cmd="sayim">⚖️ Sayım</button>
  <button type="button" data-cmd="yardim">❓ Komutlar</button>
</div>

<div class="gecmis-filtre gizli" id="gecmisFiltre"></div>

<div id="akis">
  <div id="gecmisKapsayici"></div>
  <div class="balon bot" id="hosgeldinBalon"><div class="balon-metin">Hoş geldiniz. Tüm komutları görmek için yukarıdaki ❓ Komutlar tuşuna basabilirsiniz.</div></div>
</div>

<input type="file" id="zFotoInputKamera" accept="image/*" capture="environment" style="display:none">
<input type="file" id="zFotoInputGaleri" accept="image/*" style="display:none">

<footer>
  <textarea id="girdi" rows="2" placeholder="Mesaj yapıştırın veya /cari kadıköy yazın..." aria-label="Mesaj"></textarea>
  <button id="gonder" type="button" aria-label="Gönder">➤</button>
</footer>

<!-- AYARLAR -->
<div class="modal" id="ayarModal" role="dialog" aria-modal="true" aria-labelledby="ayarBaslik">
  <div class="modal-ic">
    <strong id="ayarBaslik">Bağlantı Ayarları</strong>
    <label for="inpUrl">Web App Adresi</label>
    <input id="inpUrl" type="url" inputmode="url" autocomplete="off" spellcheck="false" placeholder="https://script.google.com/macros/s/.../exec">
    <label for="inpToken">Kullanıcı Şifreniz</label>
    <input id="inpToken" type="password" autocomplete="current-password" placeholder="Kullanıcı Şifreniz">
    <div class="hata-metni" id="ayarHata"></div>
    <p class="ipucu">Bilgiler yalnızca bu cihazda saklanır; şifre adres çubuğuna veya sunucu loglarına yazılmaz. Şifreniz yalnızca giriş isteğinin gövdesinde gönderilir.</p>
    <div style="display:flex;gap:8px;">
      <button class="onay" id="ayarKaydetBtn" type="button">Kaydet ve Giriş Yap</button>
      <button class="iptal" id="ayarKapatBtn" type="button">Kapat</button>
    </div>
    <button class="baglanti-sil" id="baglantiSilBtn" type="button">Bu cihazdaki bağlantı bilgilerini sil</button>
  </div>
</div>

<!-- Z FOTO -->
<div class="modal" id="zFotoModal" role="dialog" aria-modal="true" aria-labelledby="zFotoBaslik">
  <div class="modal-ic">
    <strong id="zFotoBaslik">📷 Z Raporu Kaydet</strong>
    <img id="zFotoOnizleme" alt="Z raporu fotoğrafı önizleme" style="max-width:100%;max-height:180px;object-fit:contain;border-radius:8px;background:#0b141a;">
    <label for="inpZTarih">Tarih (varsayılan: dün)</label>
    <input id="inpZTarih" type="date" style="color-scheme:dark;">
    <label for="inpZTutar">Z Raporu Tutarı (₺) — boş bırakılırsa yalnızca fotoğraf yüklenir</label>
    <input id="inpZTutar" type="text" inputmode="decimal" autocomplete="off" placeholder="Örn: 17.335,00">
    <div class="hata-metni" id="zFotoHata"></div>
    <div style="display:flex;gap:8px;margin-top:4px;">
      <button class="onay" id="zFotoGonderBtn" type="button">✅ Kaydet ve Yükle</button>
      <button class="iptal" id="zFotoIptalBtn" type="button">İptal</button>
    </div>
  </div>
</div>

<!-- Z FOTO KAYNAK SEÇİMİ -->
<div class="modal" id="zFotoKaynakModal" role="dialog" aria-modal="true" aria-labelledby="zFotoKaynakBaslik">
  <div class="modal-ic">
    <strong id="zFotoKaynakBaslik">📷 Z Raporu Fotoğrafı</strong>
    <p class="ipucu">Fotoğrafı şimdi çekebilir ya da galerinizdeki hazır bir görseli seçebilirsiniz.</p>
    <button class="onay" id="zFotoKameraBtn" type="button">📷 Kamera ile Çek</button>
    <button class="onay" id="zFotoGaleriBtn" type="button" style="background:#2a3942;color:var(--text);">🖼️ Galeriden Seç</button>
    <button class="iptal" id="zFotoKaynakIptalBtn" type="button">İptal</button>
  </div>
</div>

<!-- SAYIM -->
<div class="modal" id="sayimModal" role="dialog" aria-modal="true" aria-labelledby="sayimBaslik">
  <div class="modal-ic">
    <strong id="sayimBaslik">⚖️ Çimento Sayım Düzeltmesi</strong>
    <label for="inpSayim">Fiziksel sayım sonucu (kg)</label>
    <input id="inpSayim" type="text" inputmode="decimal" autocomplete="off" placeholder="Örn: 15300">
    <div class="hata-metni" id="sayimHata"></div>
    <div style="display:flex;gap:8px;margin-top:4px;">
      <button class="onay" id="sayimOnayBtn" type="button">Önizle</button>
      <button class="iptal" id="sayimIptalBtn" type="button">İptal</button>
    </div>
  </div>
</div>

<script>
(function () {
  'use strict';

  // ---------- SABİTLER & DURUM ----------
  const STORAGE_URL = 'cs_url';
  const STORAGE_TOKEN = 'cs_tok';
  const URL_DESENI = /^https:\/\/script\.google\.com\/macros\/s\/[A-Za-z0-9_-]+\/exec$/;
  const AYAR_URL_DESENI = /^https:\/\/script\.googleusercontent\.com\//;

  const durum = { sid: null, kullanici: null, komutlar: [], placeholder: '', girisSozu: null };
  const gecmisDurum = { offset: 0, limit: 30, toplam: 0, dahaVar: false, yukleniyor: false, kim: 'Tümü', idler: new Set(), kayitlar: [], tumunuGorebilir: false };
  const GONDEREN_RENK = { 'Mustafa': '#34d399', 'Turgay': '#60a5fa', 'Ersen': '#fbbf24', 'Halı Saha Z': '#c084fc' };

  const $ = function (id) { return document.getElementById(id); };
  const akis = $('akis');
  const girdi = $('girdi');
  const hosgeldinBalon = $('hosgeldinBalon');
  const gecmisKapsayici = $('gecmisKapsayici');
  const gecmisFiltre = $('gecmisFiltre');
  const kimlikRozet = $('kimlikRozet');

  // ---------- YARDIMCILAR ----------
  function getCfg() {
    return { url: localStorage.getItem(STORAGE_URL) || '', token: localStorage.getItem(STORAGE_TOKEN) || '' };
  }

  function hataEliniAyarla(el, mesaj) {
    el.textContent = mesaj || '';
  }

  function istanbulGunIso(tarih) {
    const parcalar = {};
    new Intl.DateTimeFormat('en-GB', { timeZone: 'Europe/Istanbul', year: 'numeric', month: '2-digit', day: '2-digit' })
      .formatToParts(tarih || new Date())
      .forEach(function (p) { if (p.type !== 'literal') parcalar[p.type] = p.value; });
    return parcalar.year + '-' + parcalar.month + '-' + parcalar.day;
  }

  function gunEkle(iso, fark) {
    const p = iso.split('-').map(Number);
    const d = new Date(Date.UTC(p[0], p[1] - 1, p[2] + fark));
    return d.getUTCFullYear() + '-' + String(d.getUTCMonth() + 1).padStart(2, '0') + '-' + String(d.getUTCDate()).padStart(2, '0');
  }

  function saatIstanbul() {
    return new Intl.DateTimeFormat('tr-TR', { timeZone: 'Europe/Istanbul', hour: '2-digit', minute: '2-digit' }).format(new Date());
  }

  function yeniId(onek) {
    let rastgele;
    if (window.crypto && typeof window.crypto.randomUUID === 'function') {
      rastgele = window.crypto.randomUUID().replace(/-/g, '').slice(0, 24);
    } else {
      rastgele = (Date.now().toString(36) + Math.random().toString(36).slice(2, 10) + Math.random().toString(36).slice(2, 10)).slice(0, 24);
    }
    return onek + '_' + rastgele;
  }

  // ---------- API (hepsi POST gövdesi; token/sid URL'de YOK) ----------
  async function api(istek, urlOverride) {
    const url = String(urlOverride || getCfg().url || '').trim();
    if (!url) throw new Error('Sunucu adresi ayarlı değil.');
    const ctrl = new AbortController();
    const zamanlayici = setTimeout(function () { ctrl.abort(); }, 45000);
    let resp;
    try {
      resp = await fetch(url, {
        method: 'POST',
        headers: { 'Content-Type': 'text/plain;charset=utf-8' },
        body: JSON.stringify(istek),
        signal: ctrl.signal,
        redirect: 'follow'
      });
    } catch (e) {
      if (e && e.name === 'AbortError') throw new Error('Sunucu yanıt vermedi (zaman aşımı). Lütfen tekrar deneyin.');
      throw new Error('Sunucuya ulaşılamadı. İnternet bağlantınızı kontrol edin.');
    } finally {
      clearTimeout(zamanlayici);
    }
    if (!resp.ok) throw new Error('Sunucu hatası (HTTP ' + resp.status + '). Lütfen tekrar deneyin.');
    const metin = await resp.text();
    let veri;
    try { veri = JSON.parse(metin); } catch (e) {
      throw new Error('Sunucudan beklenmeyen yanıt geldi. Web App erişimi "Herkes" olarak dağıtıldı mı ve yeni sürüm yayınlandı mı kontrol edin.');
    }
    if (!veri || typeof veri !== 'object') throw new Error('Sunucu yanıtı geçersiz.');
    return veri;
  }

  async function girisYap(token, urlOverride) {
    if (durum.girisSozu) return durum.girisSozu;
    durum.girisSozu = (async function () {
      const r = await api({ action: 'giris', token: token }, urlOverride);
      if (!r.ok) throw new Error(r.hata || 'Giriş başarısız.');
      durum.sid = r.sid;
      durum.kullanici = r.user;
      durum.komutlar = Array.isArray(r.komutlar) ? r.komutlar : [];
      durum.placeholder = typeof r.placeholder === 'string' ? r.placeholder : '';
      return r;
    })();
    try { return await durum.girisSozu; } finally { durum.girisSozu = null; }
  }

  async function kayitliGiris() {
    const cfg = getCfg();
    if (!cfg.url || !cfg.token) {
      ayarAc('Önce bağlantı bilgilerinizi girin.');
      throw new Error('Önce bağlantı ayarlarını yapın.');
    }
    await girisYap(cfg.token);
    rolUygula();
  }

  async function oturumluIstek(govde) {
    if (!durum.sid) await kayitliGiris();
    let r = await api(Object.assign({ sid: durum.sid }, govde));
    if (r && r.oturumGecersiz) {
      durum.sid = null;
      await kayitliGiris();
      r = await api(Object.assign({ sid: durum.sid }, govde));
    }
    return r;
  }

  // ---------- ROL / ARAYÜZ ----------
  function rolUygula() {
    const u = durum.kullanici;
    if (!u) { kimlikRozet.classList.add('gizli'); return; }
    kimlikRozet.textContent = u.ad;
    kimlikRozet.classList.remove('gizli');
    document.querySelectorAll('#komutCubugu button').forEach(function (btn) {
      const cmd = btn.getAttribute('data-cmd');
      btn.classList.toggle('gizli', durum.komutlar.indexOf(cmd) < 0);
    });
    if (durum.placeholder) girdi.placeholder = durum.placeholder;
  }

  // ---------- AYAR MODALI ----------
  function ayarAc(mesaj) {
    const c = getCfg();
    $('inpUrl').value = c.url;
    $('inpToken').value = c.token;
    hataEliniAyarla($('ayarHata'), mesaj || '');
    $('ayarKaydetBtn').disabled = false;
    $('ayarKaydetBtn').textContent = 'Kaydet ve Giriş Yap';
    $('ayarModal').classList.add('acik');
  }
  function ayarKapat() { $('ayarModal').classList.remove('acik'); }

  async function ayarKaydet() {
    const url = $('inpUrl').value.trim();
    const token = $('inpToken').value.trim();
    const hataKutusu = $('ayarHata');
    const btn = $('ayarKaydetBtn');
    if (!URL_DESENI.test(url)) {
      hataEliniAyarla(hataKutusu, 'Adres "https://script.google.com/macros/s/.../exec" biçiminde olmalı (/exec ile biten dağıtım adresi).');
      return;
    }
    if (!token) { hataEliniAyarla(hataKutusu, 'Kullanıcı şifrenizi girin.'); return; }
    hataEliniAyarla(hataKutusu, '');
    btn.disabled = true; btn.textContent = '⏳ Kontrol ediliyor...';
    try {
      await girisYap(token, url);
      localStorage.setItem(STORAGE_URL, url);
      localStorage.setItem(STORAGE_TOKEN, token);
      rolUygula();
      ayarKapat();
      balonEkle('bot', '✅ Giriş yapıldı: ' + durum.kullanici.ad + ' (' + durum.kullanici.rol + ')');
      gecmisYukle(true);
    } catch (e) {
      hataEliniAyarla(hataKutusu, '❌ ' + e.message);
      btn.disabled = false; btn.textContent = 'Kaydet ve Giriş Yap';
    }
  }

  let silOnayi = false;
  function baglantiSil() {
    const btn = $('baglantiSilBtn');
    if (!silOnayi) {
      silOnayi = true;
      btn.textContent = 'Emin misiniz? Silmek için tekrar basın';
      setTimeout(function () { silOnayi = false; btn.textContent = 'Bu cihazdaki bağlantı bilgilerini sil'; }, 4000);
      return;
    }
    localStorage.removeItem(STORAGE_URL);
    localStorage.removeItem(STORAGE_TOKEN);
    durum.sid = null; durum.kullanici = null; durum.komutlar = [];
    ayarKapat();
    window.location.reload();
  }

  // ---------- BALONLAR ----------
  function balonEkle(kim, metin, ekNode) {
    const div = document.createElement('div');
    div.className = 'balon ' + kim;
    const ic = document.createElement('div');
    ic.className = 'balon-metin';
    ic.textContent = metin || '';
    div.appendChild(ic);
    if (ekNode) div.appendChild(ekNode);
    const z = document.createElement('span');
    z.className = 'zaman';
    z.textContent = saatIstanbul();
    div.appendChild(z);
    akis.appendChild(div);
    akis.scrollTop = akis.scrollHeight;
    return { div: div, metinEl: ic };
  }

  function balonGuncelle(b, metin) {
    b.metinEl.textContent = metin;
    akis.scrollTop = akis.scrollHeight;
  }

  function wpLinkOlustur(metin) {
    const a = document.createElement('a');
    a.className = 'wp-paylas';
    a.target = '_blank';
    a.rel = 'noopener noreferrer';
    a.href = 'https://wa.me/?text=' + encodeURIComponent(metin);
    a.textContent = "📲 WhatsApp'ta Paylaş";
    return a;
  }

  function kopyalaBtnOlustur(metin) {
    const kop = document.createElement('button');
    kop.type = 'button';
    kop.className = 'kopyala-btn';
    kop.textContent = '📋 Kopyala';
    kop.addEventListener('click', async function () {
      let basarili = false;
      try {
        if (navigator.clipboard && window.isSecureContext) {
          await navigator.clipboard.writeText(metin);
          basarili = true;
        }
      } catch (e) {}
      if (!basarili) {
        try {
          const ta = document.createElement('textarea');
          ta.value = metin;
          ta.setAttribute('readonly', '');
          ta.style.position = 'fixed';
          ta.style.opacity = '0';
          document.body.appendChild(ta);
          ta.select();
          basarili = document.execCommand('copy');
          ta.remove();
        } catch (e2) { basarili = false; }
      }
      kop.textContent = basarili ? '✅ Kopyalandı' : '⚠️ Kopyalanamadı';
      setTimeout(function () { kop.textContent = '📋 Kopyala'; }, 1500);
    });
    return kop;
  }

  function wpPaylasBarEkle(balonDiv, metin) {
    if (!metin || !balonDiv) return;
    const bar = document.createElement('div');
    bar.className = 'balon-alt';
    bar.appendChild(wpLinkOlustur(metin));
    bar.appendChild(kopyalaBtnOlustur(metin));
    const zamanEl = balonDiv.querySelector('.zaman');
    if (zamanEl) balonDiv.insertBefore(bar, zamanEl);
    else balonDiv.appendChild(bar);
    akis.scrollTop = akis.scrollHeight;
  }

  // ---------- KOMUTLAR ----------
  async function komutCalistir(ham) {
    const cfg = getCfg();
    if (!cfg.url || !cfg.token) { ayarAc(); return; }
    ham = String(ham || '').trim();
    if (!ham) return;
    balonEkle('ben', ham);
    const m = ham.match(/^\/([^\s]+)(?:\s+([\s\S]+))?$/);
    if (!m) return;
    const cmd = m[1].toLowerCase();
    const arg = (m[2] || '').trim();
    const b = balonEkle('bot', '⏳ Alınıyor...');
    try {
      const r = await oturumluIstek({ action: 'komut', cmd: cmd, arg: arg });
      if (!r.ok) throw new Error(r.hata || 'Komut çalıştırılamadı.');
      if (r.tip && r.ozet) { // sunucu önizleme döndürdü (ör. /cimento sayim)
        b.div.remove();
        await islemGoster(ham);
        return;
      }
      b.metinEl.textContent = r.metin || '';
      wpPaylasBarEkle(b.div, r.metin || '');
    } catch (e) {
      balonGuncelle(b, '❌ ' + e.message);
    }
  }

  function gonderTik() {
    const ham = girdi.value.trim();
    if (!ham) return;
    girdi.value = '';
    girdi.style.height = 'auto';

    if (/^\/cimento\s+say[ıi]m(\s|$)/i.test(ham)) {
      balonEkle('ben', ham);
      islemGoster(ham);
      return;
    }
    if (ham.charAt(0) === '/') { komutCalistir(ham); return; }

    if (durum.kullanici && durum.kullanici.rol === 'okuma') {
      balonEkle('ben', ham);
      balonEkle('bot', 'ℹ️ Bu hesap salt okunurdur (veri yazılamaz). Rapor komutları için /yardim yazın veya yukarıdaki tuşları kullanın.');
      return;
    }

    balonEkle('ben', ham);
    const bloklar = ham.split(/^\s*-{3,}\s*$|\n\s*\n/m).map(function (b) { return b.trim(); }).filter(Boolean);
    (async function () {
      for (let i = 0; i < bloklar.length; i++) await islemGoster(bloklar[i]);
    })();
  }

  // ---------- ÖNİZLEME & KAYIT ----------
  function onizlemeKartiOlustur(r) {
    const kart = document.createElement('div');
    kart.className = 'onizleme';
    const ozet = document.createElement('div');
    ozet.className = 'ozet';
    ozet.textContent = r.ozet || '';
    kart.appendChild(ozet);

    const aks = document.createElement('div');
    aks.className = 'aksiyon';
    const onayBtn = document.createElement('button');
    onayBtn.type = 'button'; onayBtn.className = 'onay'; onayBtn.textContent = '✅ Onayla ve Yaz';
    const iptalBtn = document.createElement('button');
    iptalBtn.type = 'button'; iptalBtn.className = 'iptal'; iptalBtn.textContent = 'İptal';
    const durumEl = document.createElement('div');
    durumEl.className = 'kart-durum';

    const id = yeniId('k'); // tekrar denemelerde AYNI id → sunucu çift kaydı engeller
    let mesgul = false;

    async function gonder() {
      if (mesgul) return;
      mesgul = true;
      onayBtn.disabled = true; iptalBtn.disabled = true;
      durumEl.className = 'kart-durum';
      durumEl.textContent = "⏳ Google E-Tablo'ya yazılıyor...";
      try {
        const y = await oturumluIstek({ action: 'yaz', id: id, tip: r.tip, veri: r.veri, ham: r.ham || '' });
        if (!y.ok) {
          durumEl.className = 'kart-durum hata';
          durumEl.textContent = '❌ ' + (y.hata || 'Yazılamadı.');
          mesgul = false; onayBtn.disabled = false; iptalBtn.disabled = false;
          return;
        }
        aks.remove();
        const sonuc = document.createElement('div');
        sonuc.className = 'sonuc-metni';
        sonuc.textContent = y.mesaj || '✅ Kaydedildi.';
        kart.insertBefore(sonuc, durumEl);
        durumEl.textContent = '';
        if (!y.uyari && y.wpMetin) {
          const wpSatir = document.createElement('div');
          wpSatir.className = 'aksiyon';
          wpSatir.appendChild(wpLinkOlustur(y.wpMetin));
          if (typeof y.url === 'string' && /^https:\/\/docs\.google\.com\/spreadsheets\//.test(y.url)) {
            const satirLink = document.createElement('a');
            satirLink.className = 'satir-link';
            satirLink.href = y.url;
            satirLink.target = '_blank';
            satirLink.rel = 'noopener noreferrer';
            satirLink.textContent = '🗂 E-tabloda satırı aç ↗';
            wpSatir.appendChild(satirLink);
          }
          kart.appendChild(wpSatir);
        }
        gecmisYukle(true);
      } catch (e) {
        durumEl.className = 'kart-durum hata';
        durumEl.textContent = '❌ ' + e.message + '\n"Tekrar Dene" güvenlidir: aynı kayıt kimliği gönderildiği için çift kayıt oluşmaz.';
        mesgul = false; onayBtn.disabled = false; iptalBtn.disabled = false;
        onayBtn.textContent = '🔁 Tekrar Dene';
      }
    }

    onayBtn.addEventListener('click', gonder);
    iptalBtn.addEventListener('click', function () {
      aks.remove();
      durumEl.textContent = 'İptal edildi.';
    });
    aks.appendChild(onayBtn);
    aks.appendChild(iptalBtn);
    kart.appendChild(aks);
    kart.appendChild(durumEl);
    return kart;
  }

  async function islemGoster(ham, zorlaTur) {
    const b = balonEkle('bot', '⏳ Kontrol ediliyor...');
    let r;
    try {
      const istek = { action: 'komut', cmd: 'onizle', arg: ham };
      if (zorlaTur) istek.zorlaTur = zorlaTur;
      r = await oturumluIstek(istek);
    } catch (e) {
      balonGuncelle(b, '❌ ' + e.message);
      return;
    }
    if (!r.ok) {
      balonGuncelle(b, '❌ ' + (r.hata || 'Mesaj işlenemedi.'));
      return;
    }
    if (r.belirsiz) {
      balonGuncelle(b, '🧱 ' + Number(r.miktar).toLocaleString('tr-TR') + ' kg çimento: Gelen mi, Kullanılan mı?');
      const kutu = document.createElement('div');
      kutu.className = 'onizleme';
      const aks = document.createElement('div');
      aks.className = 'aksiyon';
      const btnG = document.createElement('button');
      btnG.type = 'button'; btnG.className = 'onay'; btnG.textContent = 'Gelen (Giriş)';
      const btnC = document.createElement('button');
      btnC.type = 'button'; btnC.className = 'onay'; btnC.style.background = '#f59e0b'; btnC.textContent = 'Kullanılan (Çıkış)';
      function sec(tur) {
        kutu.remove();
        islemGoster(ham, tur);
      }
      btnG.addEventListener('click', function () { sec('GİRİŞ'); });
      btnC.addEventListener('click', function () { sec('ÇIKIŞ'); });
      aks.appendChild(btnG);
      aks.appendChild(btnC);
      kutu.appendChild(aks);
      const zamanEl = b.div.querySelector('.zaman');
      if (zamanEl) b.div.insertBefore(kutu, zamanEl); else b.div.appendChild(kutu);
      akis.scrollTop = akis.scrollHeight;
      return;
    }
    balonGuncelle(b, 'Şunu anladım:');
    b.div.insertBefore(onizlemeKartiOlustur(r), b.div.querySelector('.zaman'));
    akis.scrollTop = akis.scrollHeight;
  }

  // ---------- Z FOTOĞRAFI ----------
  let hazirZFoto = null;

  function zFotoSec() {
    const cfg = getCfg();
    if (!cfg.url || !cfg.token) { ayarAc(); return; }
    if (!durum.kullanici || durum.kullanici.rol === 'okuma' || durum.komutlar.indexOf('zfoto') < 0) {
      balonEkle('bot', 'ℹ️ Bu hesap için Z fotoğrafı yükleme yetkisi yok.');
      return;
    }
    $('zFotoKaynakModal').classList.add('acik');
  }

  function zFotoKaynakKapat() { $('zFotoKaynakModal').classList.remove('acik'); }

  function zFotoKaynakSec(kameraMi) {
    zFotoKaynakKapat();
    const inp = $(kameraMi ? 'zFotoInputKamera' : 'zFotoInputGaleri');
    inp.value = '';
    inp.click();
  }

  function gorselKucult(file, maxBoyut, kalite) {
    maxBoyut = maxBoyut || 1600;
    kalite = kalite || 0.78;
    return new Promise(function (resolve, reject) {
      const reader = new FileReader();
      reader.onerror = function () { reject(new Error('Dosya okunamadı.')); };
      reader.onload = function () {
        const img = new Image();
        img.onerror = function () { reject(new Error('Geçersiz görsel dosyası.')); };
        img.onload = function () {
          let w = img.width, h = img.height;
          if (w > maxBoyut || h > maxBoyut) {
            if (w >= h) { h = Math.round(h * maxBoyut / w); w = maxBoyut; }
            else { w = Math.round(w * maxBoyut / h); h = maxBoyut; }
          }
          const canvas = document.createElement('canvas');
          canvas.width = w; canvas.height = h;
          canvas.getContext('2d').drawImage(img, 0, 0, w, h);
          resolve(canvas.toDataURL('image/jpeg', kalite));
        };
        img.src = reader.result;
      };
      reader.readAsDataURL(file);
    });
  }

  function zFotoKapat() {
    $('zFotoModal').classList.remove('acik');
    hazirZFoto = null;
  }

  async function zFotoIslendi(e) {
    const file = e.target.files && e.target.files[0];
    if (!file) return;
    if (file.type && file.type.indexOf('image/') !== 0) {
      balonEkle('bot', '❌ Lütfen bir fotoğraf seçin.');
      return;
    }
    const b = balonEkle('bot', '⏳ Fotoğraf hazırlanıyor...');
    try {
      const dataUrl = await gorselKucult(file);
      const base64 = dataUrl.split(',')[1];
      if (!base64) throw new Error('Fotoğraf dönüştürülemedi.');
      b.div.remove();
      hazirZFoto = { dataUrl: dataUrl, base64: base64 };
      $('zFotoOnizleme').src = dataUrl;
      $('inpZTarih').value = gunEkle(istanbulGunIso(), -1); // dün (İstanbul)
      $('inpZTutar').value = '';
      hataEliniAyarla($('zFotoHata'), '');
      $('zFotoGonderBtn').disabled = false;
      $('zFotoGonderBtn').textContent = '✅ Kaydet ve Yükle';
      $('zFotoModal').classList.add('acik');
      setTimeout(function () { $('inpZTutar').focus(); }, 100);
    } catch (err) {
      balonGuncelle(b, '❌ Fotoğraf hazırlanamadı: ' + err.message);
    }
  }

  async function zFotoGonder() {
    if (!hazirZFoto) return;
    const hataKutusu = $('zFotoHata');
    const btn = $('zFotoGonderBtn');
    const tarihIso = $('inpZTarih').value.trim();
    const tutarHam = $('inpZTutar').value.trim();

    const dm = tarihIso.match(/^(\d{4})-(\d{2})-(\d{2})$/);
    if (!dm) { hataEliniAyarla(hataKutusu, 'Lütfen takvimden geçerli bir tarih seçin.'); return; }
    const y = +dm[1], mo = +dm[2], d = +dm[3];
    const dt = new Date(Date.UTC(y, mo - 1, d));
    if (dt.getUTCFullYear() !== y || dt.getUTCMonth() !== mo - 1 || dt.getUTCDate() !== d) {
      hataEliniAyarla(hataKutusu, 'Geçersiz tarih.'); return;
    }
    if (tarihIso > istanbulGunIso()) { hataEliniAyarla(hataKutusu, 'Gelecekteki bir tarih seçilemez.'); return; }
    if (tutarHam && !/^\d{1,3}(?:\.\d{3})*(?:,\d{1,2})?$|^\d+(?:[.,]\d{1,2})?$/.test(tutarHam)) {
      hataEliniAyarla(hataKutusu, 'Geçerli bir tutar girin (ör. 17.335,00).'); return;
    }

    const tarihTr = String(d).padStart(2, '0') + '/' + String(mo).padStart(2, '0') + '/' + y;
    const tarihYazi = String(d).padStart(2, '0') + '.' + String(mo).padStart(2, '0') + '.' + y;
    const ham = tutarHam ? tarihTr + ' - ' + tutarHam : '📷 Z Raporu Fotoğrafı (' + tarihYazi + ')';
    const id = yeniId('zf');
    const veri = { tarihIso: tarihIso, base64: hazirZFoto.base64, mimeType: 'image/jpeg', tutarHam: tutarHam };

    btn.disabled = true; btn.textContent = '⏳ Yükleniyor...';
    zFotoKapat();
    balonEkle('ben', '📷 ' + ham);
    const b = balonEkle('bot', "⏳ Tabloya yazılıyor ve Drive'a yükleniyor...");
    try {
      const r = await oturumluIstek({ action: 'yaz', id: id, tip: 'zfoto', veri: veri, ham: ham });
      if (!r.ok) { balonGuncelle(b, '❌ ' + (r.hata || 'Kaydedilemedi.')); return; }
      balonGuncelle(b, r.mesaj || '✅ Kaydedildi.');
      if (!r.uyari && r.wpMetin) wpPaylasBarEkle(b.div, r.wpMetin);
      gecmisYukle(true);
    } catch (e) {
      balonGuncelle(b, '❌ ' + e.message + '\n(Z fotoğrafı için otomatik tekrar yok; kaydın oluşup oluşmadığını geçmişten kontrol edip gerekirse tekrar yükleyin.)');
    }
  }

  // ---------- SAYIM ----------
  function sayimAc() {
    if (!durum.kullanici || durum.komutlar.indexOf('sayim') < 0) {
      balonEkle('bot', 'ℹ️ Sayım düzeltmesi sadece yönetici tarafından yapılabilir.');
      return;
    }
    $('inpSayim').value = '';
    hataEliniAyarla($('sayimHata'), '');
    $('sayimOnayBtn').disabled = false;
    $('sayimModal').classList.add('acik');
    setTimeout(function () { $('inpSayim').focus(); }, 100);
  }
  function sayimKapat() { $('sayimModal').classList.remove('acik'); }
  function sayimGonder() {
    const ham = $('inpSayim').value.trim();
    if (!/^[\d.,]+$/.test(ham) || !/\d/.test(ham)) {
      hataEliniAyarla($('sayimHata'), 'Geçerli bir sayım miktarı girin (kg).');
      return;
    }
    sayimKapat();
    const komut = '/cimento sayim ' + ham;
    balonEkle('ben', komut);
    islemGoster(komut);
  }

  // ---------- SOHBET GEÇMİŞİ ----------
  function tarihAyracYazi(iso) {
    if (!/^\d{4}-\d{2}-\d{2}$/.test(iso || '')) return iso || '';
    const bugun = istanbulGunIso();
    if (iso === bugun) return 'Bugün';
    if (iso === gunEkle(bugun, -1)) return 'Dün';
    const p = iso.split('-');
    return p[2] + '.' + p[1] + '.' + p[0];
  }

  function gecmisFiltreCiz(kullanicilar) {
    if (!gecmisDurum.tumunuGorebilir || !kullanicilar || !kullanicilar.length) {
      gecmisFiltre.classList.add('gizli');
      gecmisFiltre.textContent = '';
      return;
    }
    const secenekler = ['Tümü'].concat(kullanicilar);
    gecmisFiltre.textContent = '';
    secenekler.forEach(function (ad) {
      const btn = document.createElement('button');
      btn.type = 'button';
      btn.textContent = ad === 'Tümü' ? '👥 Tümü' : ad;
      if (gecmisDurum.kim === ad) btn.classList.add('aktif');
      btn.addEventListener('click', function () {
        if (gecmisDurum.kim === ad && !gecmisDurum.yukleniyor) return;
        gecmisDurum.kim = ad;
        gecmisYukle(true);
      });
      gecmisFiltre.appendChild(btn);
    });
    gecmisFiltre.classList.remove('gizli');
  }

  function gecmisKartOlustur(rec) {
    const benMi = durum.kullanici && rec.kim === durum.kullanici.ad;
    const div = document.createElement('div');
    div.className = 'balon ' + (benMi ? 'ben' : 'bot');

    if (!benMi && gecmisDurum.tumunuGorebilir) {
      const etiket = document.createElement('span');
      etiket.className = 'gonderen-etiket';
      etiket.style.color = GONDEREN_RENK[rec.kim] || '#00a884';
      etiket.textContent = '👤 ' + rec.kim;
      div.appendChild(etiket);
    }
    if (rec.ham) {
      const hamDiv = document.createElement('div');
      hamDiv.className = 'balon-metin';
      hamDiv.textContent = rec.ham;
      div.appendChild(hamDiv);
    }
    if (rec.ozet) {
      const kanit = document.createElement('div');
      kanit.className = 'gecmis-kanit';
      // Çalışan bir Bağlantı varsa (yönetici) "YAZILDI" ibaresi ilgili e-tablo satırını açar.
      if (typeof rec.url === 'string' && /^https:\/\/docs\.google\.com\/spreadsheets\//.test(rec.url)) {
        const ust = document.createElement('a');
        ust.className = 'gecmis-kanit-ust linkli';
        ust.href = rec.url;
        ust.target = '_blank';
        ust.rel = 'noopener noreferrer';
        ust.title = 'E-tablodaki ilgili satırı aç';
        ust.textContent = '✓ ' + (rec.durum || 'YAZILDI') + ' (Tablo kaydı) — satırı aç ↗';
        kanit.appendChild(ust);
      } else {
        const ust = document.createElement('span');
        ust.className = 'gecmis-kanit-ust';
        ust.textContent = '✓ ' + (rec.durum || 'YAZILDI') + ' (Tablo kaydı)';
        kanit.appendChild(ust);
      }
      const oz = document.createElement('div');
      oz.textContent = rec.ozet;
      kanit.appendChild(oz);
      div.appendChild(kanit);
    }
    const z = document.createElement('span');
    z.className = 'zaman';
    z.textContent = rec.saat || '';
    div.appendChild(z);
    return div;
  }

  function gecmisCiz() {
    gecmisKapsayici.textContent = '';
    const ust = document.createElement('div');
    ust.className = 'gecmis-ust';

    if (gecmisDurum.dahaVar) {
      const btn = document.createElement('button');
      btn.type = 'button';
      btn.className = 'eski-yukle-btn';
      const kalan = Math.max(0, gecmisDurum.toplam - gecmisDurum.kayitlar.length);
      btn.textContent = gecmisDurum.yukleniyor ? '⏳ Yükleniyor...' : '⬆️ Daha eski kayıtları yükle (' + kalan + ' kayıt daha)';
      btn.disabled = gecmisDurum.yukleniyor;
      btn.addEventListener('click', function () { gecmisYukle(false); });
      ust.appendChild(btn);
    }

    const bilgi = document.createElement('div');
    bilgi.className = 'gecmis-bilgi';
    if (gecmisDurum.yukleniyor && !gecmisDurum.kayitlar.length) {
      bilgi.textContent = "⏳ Geçmiş kayıtlar Google E-Tablo'dan yükleniyor...";
    } else if (!gecmisDurum.kayitlar.length) {
      bilgi.textContent = gecmisDurum.kim !== 'Tümü'
        ? '📭 ' + gecmisDurum.kim + ' için henüz kayıt yok.'
        : '📭 Henüz işlenmiş kayıt bulunmuyor.';
    } else {
      const baslik = gecmisDurum.tumunuGorebilir
        ? (gecmisDurum.kim === 'Tümü' ? 'Tüm kullanıcılar' : gecmisDurum.kim)
        : 'Kendi kayıtlarınız';
      bilgi.textContent = baslik + ': ' + gecmisDurum.kayitlar.length + ' / ' + gecmisDurum.toplam + ' kayıt gösteriliyor';
    }
    ust.appendChild(bilgi);
    gecmisKapsayici.appendChild(ust);

    hosgeldinBalon.classList.toggle('gizli', gecmisDurum.kayitlar.length > 0);

    let sonTarih = '';
    gecmisDurum.kayitlar.forEach(function (rec) {
      if (rec.tarih && rec.tarih !== sonTarih) {
        sonTarih = rec.tarih;
        const ayrac = document.createElement('div');
        ayrac.className = 'tarih-ayrac';
        ayrac.textContent = tarihAyracYazi(rec.tarih);
        gecmisKapsayici.appendChild(ayrac);
      }
      gecmisKapsayici.appendChild(gecmisKartOlustur(rec));
    });
  }

  function gecmisYenile() {
    if (!durum.kullanici) { baslat(); return; }
    gecmisYukle(true);
  }

  async function gecmisYukle(sifirla) {
    if (sifirla === undefined) sifirla = true;
    const cfg = getCfg();
    if (!cfg.url || !cfg.token || gecmisDurum.yukleniyor) return;

    if (sifirla) {
      gecmisDurum.offset = 0;
      gecmisDurum.toplam = 0;
      gecmisDurum.dahaVar = false;
      gecmisDurum.kayitlar = [];
      gecmisDurum.idler = new Set();
    }

    gecmisDurum.yukleniyor = true;
    const eskiYukseklik = akis.scrollHeight;
    const eskiScrollTop = akis.scrollTop;
    gecmisCiz();

    try {
      const istek = { action: 'komut', cmd: 'gecmis', offset: gecmisDurum.offset, limit: gecmisDurum.limit };
      if (gecmisDurum.tumunuGorebilir && gecmisDurum.kim !== 'Tümü') istek.kim = gecmisDurum.kim;
      const r = await oturumluIstek(istek);
      if (!r.ok) throw new Error(r.hata || 'Geçmiş alınamadı.');
      if (!Array.isArray(r.kayitlar)) throw new Error("Sunucu geçmişi beklenen biçimde döndürmedi. Web App'e yeni sürüm dağıtıldığından emin olun.");

      gecmisDurum.tumunuGorebilir = !!r.tumunuGorebilir;
      gecmisDurum.toplam = Number(r.toplam) || 0;
      gecmisDurum.dahaVar = !!r.dahaVar;
      gecmisDurum.offset = (Number(r.offset) || 0) + r.kayitlar.length;

      const yeniListe = [];
      r.kayitlar.forEach(function (rec) {
        const id = String(rec.id);
        if (!gecmisDurum.idler.has(id)) {
          gecmisDurum.idler.add(id);
          yeniListe.push(rec);
        }
      });
      gecmisDurum.kayitlar = sifirla ? yeniListe : yeniListe.concat(gecmisDurum.kayitlar);

      gecmisFiltreCiz(r.kullanicilar || []);
      gecmisDurum.yukleniyor = false;
      gecmisCiz();

      if (sifirla) akis.scrollTop = akis.scrollHeight;
      else akis.scrollTop = eskiScrollTop + (akis.scrollHeight - eskiYukseklik);
    } catch (e) {
      gecmisDurum.yukleniyor = false;
      gecmisCiz();
      const errDiv = document.createElement('div');
      errDiv.className = 'gecmis-bilgi hata';
      errDiv.textContent = '⚠️ Geçmiş yüklenemedi: ' + e.message;
      gecmisKapsayici.prepend(errDiv);
    }
  }

  // ---------- BAŞLATMA ----------
  async function baslat() {
    const cfg = getCfg();
    if (!cfg.url || !cfg.token) {
      ayarAc('Başlamak için Web App adresinizi ve kullanıcı şifrenizi girin.');
      return;
    }
    try {
      await girisYap(cfg.token);
      rolUygula();
      gecmisYukle(true);
    } catch (e) {
      balonEkle('bot', '❌ ' + e.message);
      ayarAc('Bağlantı doğrulanamadı: ' + e.message);
    }
  }

  function olaylariBagla() {
    $('gonder').addEventListener('click', gonderTik);
    girdi.addEventListener('keydown', function (e) {
      if (e.key === 'Enter' && !e.shiftKey && window.innerWidth > 768) {
        e.preventDefault();
        gonderTik();
      }
    });
    girdi.addEventListener('input', function () {
      girdi.style.height = 'auto';
      girdi.style.height = Math.min(girdi.scrollHeight, 130) + 'px';
    });

    document.querySelectorAll('#komutCubugu button').forEach(function (btn) {
      btn.addEventListener('click', function () {
        const cmd = btn.getAttribute('data-cmd');
        if (cmd === 'zfoto') { zFotoSec(); return; }
        if (cmd === 'sayim') { sayimAc(); return; }
        komutCalistir('/' + cmd);
      });
    });

    $('yenileBtn').addEventListener('click', gecmisYenile);
    $('ayarBtn').addEventListener('click', function () { ayarAc(''); });
    $('ayarKaydetBtn').addEventListener('click', ayarKaydet);
    $('ayarKapatBtn').addEventListener('click', ayarKapat);
    $('baglantiSilBtn').addEventListener('click', baglantiSil);
    $('inpToken').addEventListener('keydown', function (e) { if (e.key === 'Enter') { e.preventDefault(); ayarKaydet(); } });

    $('zFotoInputKamera').addEventListener('change', zFotoIslendi);
    $('zFotoInputGaleri').addEventListener('change', zFotoIslendi);
    $('zFotoKameraBtn').addEventListener('click', function () { zFotoKaynakSec(true); });
    $('zFotoGaleriBtn').addEventListener('click', function () { zFotoKaynakSec(false); });
    $('zFotoKaynakIptalBtn').addEventListener('click', zFotoKaynakKapat);
    $('zFotoGonderBtn').addEventListener('click', zFotoGonder);
    $('zFotoIptalBtn').addEventListener('click', zFotoKapat);

    $('sayimOnayBtn').addEventListener('click', sayimGonder);
    $('sayimIptalBtn').addEventListener('click', sayimKapat);
    $('inpSayim').addEventListener('keydown', function (e) { if (e.key === 'Enter') { e.preventDefault(); sayimGonder(); } });
  }

  olaylariBagla();
  if ('serviceWorker' in navigator) {
    navigator.serviceWorker.register('./sw.js').catch(function () {});
  }
  baslat();
})();
</script>
</body>
</html>
