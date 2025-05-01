AutoSecretDungeon wiki'sine hoş geldiniz!

Bu phBot eklentisi, üst ve alt gizli zindanları otomatikleştirmenizi sağlar.

![image](https://github.com/user-attachments/assets/8d6cb300-f108-4099-a6db-c539df4308d6)

# Kılavuz
- Party Leader kısmına, partiyi yönetecek karakterin ismini yazın.
- Party number kısmına, zindana girmeden önce gerekli olan oyuncu sayısını yazın.
- Max tries kısmını ayarlayın. Bu, partinin hazır olup olmadığını kontrol etmek için parti lideri tarafından kullanılır. Her kontrol 10 saniyedir. Örneğin 100, yaklaşık 16 dakikalık süre verir. Önemli! Parti belirtilen denemeler sonrası hâlâ hazır değilse, zindana giremezsiniz. Bu yüzden partinizin toplanmasına yetecek kadar yüksek bir sayı girin.
- upper ve lower dungeon profili adlarını girin.
- upper veya lower dungeon a girme kutusunu işaretleyin.
- Eğitim alanı (training area) isimlerini ayarlayın. Varsayılan olarak aşağıdaki gibidir. Daha fazla bilgi için aşağıya bakın.
Eğitim alanları:
  - Gather spot: Ancient History Scholar NPC’sine yakın bekleme noktası.
  - Buffup spot: Zindana girdikten sonra karakterlerin buff alması için olan eğitim alanı.
  - Hunt spot: Asıl avlanma noktası.
- ilerde tekrar kullanım için kaydet “Save config” butonuna basmayı unutmayın.

# Yönetici ayarları

“Return on login” ve “Start bot on login” seçeneklerini işaretleyin.

![image](https://github.com/user-attachments/assets/78fa1da1-b98e-4af1-8442-e4395823e127)

# Profiller 
Her zindan için ayrı profile ihtiyacınız var. Bunun nedeni, farklı eğitim alanlarının ayarlanmasıdır. İki örnek profili burada indirebilirsiniz:
[Alt Zindan Profili](https://github.com/Allurbasearebelongtous/AutoSecretDungeon/blob/main/Brontes_QM.AutoLowerProfile.json)
[Üst Zindan Profili](https://github.com/Allurbasearebelongtous/AutoSecretDungeon/blob/main/Brontes_QM.AutoUpperProfile.json)

# Eğitim alanı (Training areas)

![image](https://github.com/user-attachments/assets/f6f85c3f-805a-4a0d-b012-94b591503007) 

![image](https://github.com/user-attachments/assets/6f543997-7c96-4010-b151-4783b3355b81)

Eğitim alanı ayarları Botta tanımlı olan eğitim alanları ile eklentinin GUI penceresinde tanımlanan alanlar ile eşleştiğinden emin olun.

Gather spot: NPC’ye yürüyüş skriptinin son koordinatıdır.

Liderin zindana giriş öncesi partideki oyuncu sayısını kontrol etmesini sağlar.

NPC’ye yürüme scriptini içerir.

Örnek scriptleri burdan indirebilirsiniz:

[DwToAncientHistoryScholar.txt](https://github.com/Allurbasearebelongtous/AutoSecretDungeon/blob/main/DwToAncientHistoryScholar.txt)

[SamToAncientHistoryScholar.txt](https://github.com/Allurbasearebelongtous/AutoSecretDungeon/blob/main/SamToAncientHistoryScholar.txt)

Buff spot: Zindana girdikten sonra güvenli bir buff alma bölgesidir. Parti lideri zindana girdikten sonra 15 saniye bekler.

Hunt spot: Avlanma bölgesidir. Bards için teleport noktasına yakın yerler önerilir. Cleric'ler için ise biraz daha uzak yerler tercih edilmeli, özellikle üst zindandaki unique’lerden menzilli hasar almamaları için.

# Giriş koşulu 

Çantanızda gizli anahtarlar olmalıdır. Bunları depodan veya loncadan almanızı öneririm. Ölmeniz durumunda anahtar kaybını önlemek için 10’dan fazla bulundurmanızı önermem. Botu, eşyaları guild deposundan veya normal depodan alacak şekilde ayarlayabilirsiniz.
Benim gibi guild deposu kullanıyorsanız, başka bir karakteriniz tarafından erişim sağlanma ihtimaline karşı 1’den fazla anahtar almaya calisin.

# Tamamlanma 

Şu anda net bir çıkış koşulu yok. Zindan bittikten (yaklaşık 30 dakika) sonra karakterler oyun dünyasına döner ve ardından bağlantıyı keser. Bu, oyun yükleme aşamasında her şeyin sıfırlanması ve yorgunluk (fatigue) sisteminin sıfırlanması içindir.