# 🧠 Ultrasound Segmentation – Projekat iz predmeta Principi prezentacije i prepoznavanje oblika

Ovaj projekat prikazuje implementaciju **Attention U-Net** arhitekture za segmentaciju ultrazvučnih snimaka.  
Model je treniran na dataset-u koji sadrži ultrazvučne slike i njihove odgovarajuće maske, sa ciljem da nauči precizno razdvajanje objekta od pozadine.

## 📋 Opis projekta

Cilj projekta je bio da se napravi **model dubokog učenja** koji automatski prepoznaje i izdvoji regije interesa na ultrazvučnim slikama pomoću tehnika segmentacije.  
Attention U-Net koristi mehanizme pažnje (attention gates) kako bi mreža naučila da se fokusira samo na relevantne delove slike.

## ⚙️ Korišćene tehnologije

- Python  
- TensorFlow / Keras  
- NumPy  
- Matplotlib  
- Google Colab  

## 🧩 Struktura modela

Model sadrži:
- Encoder deo koji ekstraktuje osobine slike,  
- Decoder deo koji rekonstruiše masku,  
- Attention mehanizam koji poboljšava preciznost segmentacije.

## 📈 Rezultati

Model je treniran u 20 epoha, sa batch size od 8.  
Na validacionom skupu ostvario je dobre rezultate po meri **IoU (Intersection over Union)**, a vizuelne maske su pokazale visoku tačnost i stabilnost predikcija.

## 🔍 Zaključak

Projekat pokazuje potencijal primene **dubokih neuronskih mreža** u obradi medicinskih snimaka.  
Attention U-Net arhitektura omogućava preciznije izdvajanje regija interesa i može se koristiti kao podrška u dijagnostičkim procesima.

---

📁 *Autor:* **Marijan Castvan**  
📅 *Godina:* 2025  
🎓 *Predmet:* Principi prezentacije i prepoznavanje oblika  
🏫 *Univerzitet u Novom Sadu*
