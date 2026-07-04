# AI CV Analiz ve Kariyer Danışmanı

> **Geliştirici:** Necmeddin Tekik  
> **Ders:** Final Projesi 1 — 2026  
> **Teknolojiler:** Python · Streamlit · Google Gemini API · Groq API · SQLite

---

## 🚀 Özellikler

| Özellik | Açıklama |
|---|---|
| 🤖 Çift AI Modeli | Gemini (Flash/Pro) ve Groq (Llama/Mixtral) desteği |
| 📊 Puan Göstergesi | 0–100 arası görsel gauge grafiği |
| ✅ Güçlü Yönler | Yeşil kart listesi |
| ❌ Eksikler | Kırmızı kart listesi |
| 🎯 Meslek Önerileri | Badge/etiket formatında |
| 💡 Kariyer Tavsiyeleri | Adım adım aksiyon maddeleri |
| 📄 PDF Export | fpdf2 ile rapor oluşturma |
| 📝 Word Export | python-docx ile .docx oluşturma |
| 📊 CSV Export | Tüm geçmiş, tek tıkla indirme |
| 🗃️ SQLite | Tüm analizler kalıcı olarak kaydedilir |
| 🔍 Arama | Geçmiş analizlerde isim/alan/içerik arama |
| 📈 İstatistikler | Plotly grafiklerle detaylı analitik |

---

## 📁 Dosya Yapısı

```
final_proje_03_cvanaliz_127/
├── app.py              # Ana Streamlit uygulaması
├── database.py         # SQLite CRUD işlemleri
├── ai_models.py        # Gemini & Groq API entegrasyonları
├── export_utils.py     # PDF, Word, CSV dışa aktarma
├── requirements.txt    # Python bağımlılıkları
├── .env.example        # API anahtar şablonu
└── README.md           # Bu dosya
```

---

## ⚙️ Kurulum

### 1. Bağımlılıkları Kur
```bash
pip install -r requirements.txt
```

### 2. API Anahtarlarını Ayarla
`.env.example` dosyasını `.env` olarak kopyalayın ve kendi anahtarlarınızı girin:

```bash
copy .env.example .env
```

`.env` dosyasını düzenleyin:
```
GEMINI_API_KEY=AIza...gerçek_anahtarınız
GROQ_API_KEY=gsk_...gerçek_anahtarınız
```

#### API Anahtarları Nereden Alınır?
- **Gemini:** https://aistudio.google.com/app/apikey (Ücretsiz)
- **Groq:** https://console.groq.com/keys (Ücretsiz, hızlı)

### 3. Uygulamayı Başlat
```bash
streamlit run app.py
```

Tarayıcınızda `http://localhost:8501` adresine gidin.

---

## 🗃️ Veritabanı Şeması

```sql
CREATE TABLE analizler (
    id            INTEGER PRIMARY KEY AUTOINCREMENT,
    isim          TEXT NOT NULL,
    tarih         TEXT NOT NULL,
    meslek_alani  TEXT NOT NULL,
    cv_metni      TEXT NOT NULL,
    analiz_sonucu TEXT NOT NULL,  -- JSON formatında
    puan          INTEGER NOT NULL,
    ai_model      TEXT DEFAULT 'Gemini'
);
```

---

## 🤖 AI Çıktı Formatı

```json
{
    "puan": 78,
    "guclu_yonler": ["Python", "SQL", "Problem Çözme"],
    "eksikler": ["Docker", "AWS", "MLOps"],
    "onerilen_meslekler": ["Veri Bilimci", "ML Mühendisi"],
    "oneriler": [
        "Docker öğrenmek için resmi belgeleri takip edin.",
        "AWS Cloud Practitioner sertifikasına hazırlanın."
    ]
}
```

---

## 📊 Desteklenen Meslek Alanları

- 💻 Yazılım
- 📊 Data Science
- 🎓 Eğitim
- 💰 Finans
- 📣 Pazarlama
- 🎨 Tasarım
