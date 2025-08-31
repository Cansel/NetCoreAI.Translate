# 🌍 NetCoreAI.TranslateApp

Bu proje, **C# (.NET 8)** kullanılarak geliştirilmiş bir **çeviri uygulamasıdır**.  
Kullanıcıdan alınan metinleri **Google Gemini API** üzerinden farklı dillere çevirir.

## 🚀 Özellikler
- Konsol tabanlı kullanıcı arayüzü  
- `appsettings.json` dosyasından **Gemini API anahtarını** okur  
- İki farklı mod:
  1. **Hızlı Çeviri** → Türkçe → İngilizce  
  2. **Özel Dil Seçimi** → Kullanıcı kaynak ve hedef dili seçer  
- Desteklenen diller:
  - Türkçe  
  - İngilizce  
  - Almanca  
  - Fransızca  
  - İspanyolca  
  - İtalyanca  
  - Portekizce  

## 📂 Proje Yapısı
- **Program.cs** → Ana uygulama, menü ve çeviri akışı  
- **appsettings.json** → API anahtarı konfigürasyonu  
- **QuickTranslateAsync** → Hızlı Türkçe → İngilizce çeviri fonksiyonu  
- **CustomTranslateAsync** → Kaynak ve hedef dil seçerek çeviri yapar  
- **TranslateTextAsync** → Gemini API’ye çeviri isteği gönderir  

## ⚙️ Kurulum
1. Bu projeyi klonlayın veya indirin:  
   ```bash
   git clone https://github.com/<kullanici-adiniz>/NetCoreAI.TranslateApp.git
   cd NetCoreAI.TranslateApp
## 2. appsettings.json dosyasını oluşturun ve kendi Gemini API anahtarınızı ekleyin:
{
  "GeminiApiKey": "YOUR_API_KEY_HERE"
}
## 3. Uygulamayı çalıştırın: dotnet run

## 🖥️ Kullanım

Program açıldığında menüden seçim yapabilirsiniz:

=============== ANA MENÜ ===============
[1] Hızlı Çeviri (Türkçe -> İngilizce)
[2] Özel Dil Seçimi ile Çeviri
[3] Çıkış
Seçiminizi yapın (1-3):


1 seçerseniz: Türkçe → İngilizce çeviri yapar.

2 seçerseniz: Kaynak ve hedef dilleri seçip istediğiniz çeviriyi yapabilirsiniz.

3 seçerseniz: Uygulamadan çıkılır.

## 📊 Örnek Çalışma
<img width="541" height="462" alt="image" src="https://github.com/user-attachments/assets/4a28ea66-ddd9-4ad1-84e5-e338ce8c3360" />
<img width="880" height="338" alt="image" src="https://github.com/user-attachments/assets/6a4dd2b3-fc85-4710-b008-cdad808df57e" />

## ✍️ Not: bin/ ve obj/ klasörleri .gitignore ile dışlanmıştır.

---

👉 İstersen ben bunu sana **hazır `README.md` dosyası** olarak projene eklenebilir şekilde çıkartayım. İstiyor musun?


