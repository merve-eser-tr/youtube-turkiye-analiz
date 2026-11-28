# ===== GÜNLÜK VERİ TOPLAMA (GitHub Actions) =====
# Colab'daki youtube_gunluk ile aynı mantık. Farklar:
# - Anahtar GitHub Secrets'tan okunuyor (os.environ)
# - Dosyalar Drive yerine depoya kaydediliyor
import requests, os
import pandas as pd
from datetime import date, datetime, timedelta, timezone

API_KEY = os.environ["YOUTUBE_API_KEY"]
url = "https://www.googleapis.com/youtube/v3/videos"
search_url = "https://www.googleapis.com/youtube/v3/search"

# --- Yardımcı fonksiyonlar ---
def satir(v, kat_adi):
    return {
        "tarih": str(date.today()),
        "kategori": kat_adi,
        "video_id": v["id"],
        "baslik": v["snippet"]["title"],
        "kanal": v["snippet"]["channelTitle"],
        "yayin_tarihi": v["snippet"]["publishedAt"],
        "izlenme": int(v["statistics"].get("viewCount", 0)),
        "begeni": int(v["statistics"].get("likeCount", 0)),
        "yorum": int(v["statistics"].get("commentCount", 0)),
        "dil": v["snippet"].get("defaultAudioLanguage", v["snippet"].get("defaultLanguage", "")),
    }

def kaydet(df, dosya):
    bugun = str(date.today())
    if os.path.exists(dosya):
        eski = pd.read_csv(dosya, usecols=["tarih"])
        if bugun in eski["tarih"].astype(str).values:
            print(dosya, "→ bugün zaten kaydedilmiş, ATLANDI.")
            return
        df.to_csv(dosya, mode="a", header=False, index=False)
    else:
        df.to_csv(dosya, index=False)
    print(dosya, "→ kaydedildi. Toplam satır:", len(pd.read_csv(dosya)))

# --- 1) Kategoriler ---
cats = requests.get("https://www.googleapis.com/youtube/v3/videoCategories",
    params={"part": "snippet", "regionCode": "TR", "hl": "tr", "key": API_KEY}).json()
kategoriler = {c["id"]: c["snippet"]["title"] for c in cats["items"] if c["snippet"]["assignable"]}

# --- 2) Popüler liste (12 kategori) ---
rows = []
for kat_id, kat_adi in kategoriler.items():
    sayfa, adet = None, 0
    while adet < 200:
        p = {"part": "snippet,statistics", "chart": "mostPopular", "regionCode": "TR",
             "videoCategoryId": kat_id, "maxResults": 50, "key": API_KEY}
        if sayfa:
            p["pageToken"] = sayfa
        cevap = requests.get(url, params=p).json()
        if "items" not in cevap:
            break
        for v in cevap["items"]:
            rows.append(satir(v, kat_adi))
        adet += len(cevap["items"])
        sayfa = cevap.get("nextPageToken")
        if not sayfa:
            break
kaydet(pd.DataFrame(rows), "youtube_veri.csv")

# --- 3) Eğitim ve Seyahat (Türkçe kelimelerle arama) ---
anahtar = {
    "27": "konu anlatımı|ders|nasıl yapılır|öğren",
    "19": "gezi|tatil|gezilecek yerler|vlog",
}
yedi_gun_once = (datetime.now(timezone.utc) - timedelta(days=7)).strftime("%Y-%m-%dT%H:%M:%SZ")
rows_tr = []
for kat_id, q in anahtar.items():
    sayfa = None
    for _ in range(4):
        p = {"part": "id", "type": "video", "regionCode": "TR", "relevanceLanguage": "tr",
             "videoCategoryId": kat_id, "q": q, "order": "viewCount",
             "publishedAfter": yedi_gun_once, "maxResults": 50, "key": API_KEY}
        if sayfa:
            p["pageToken"] = sayfa
        cevap = requests.get(search_url, params=p).json()
        idler = [i["id"]["videoId"] for i in cevap.get("items", [])]
        if idler:
            for v in requests.get(url, params={"part": "snippet,statistics", "id": ",".join(idler), "key": API_KEY}).json().get("items", []):
                rows_tr.append(satir(v, kategoriler[kat_id]))
        sayfa = cevap.get("nextPageToken")
        if not sayfa:
            break
kaydet(pd.DataFrame(rows_tr), "youtube_arama_tr.csv")
