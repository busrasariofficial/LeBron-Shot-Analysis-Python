 Python ile LeBron James Şut Analizi (Shot Chart)

Bu proje, Kaggle üzerindeki "LeBron James Career Shots" veri setini kullanarak, NBA tarihinin en önemli oyuncularından LeBron James'in kariyer şut haritasını (Shot Chart) ve bölgesel verimlilik analizini içerir.

 Proje Amacı
Veri analitiği yöntemlerini kullanarak bir oyuncunun saha üzerindeki "konfor alanlarını" ve verimlilik trendlerini görselleştirmek. Göz testiyle fark edilemeyen bölgesel yoğunlukları istatistiksel grafiklerle kanıtlamak.

 Kullanılan Teknolojiler
* Dil: Python
* Kütüphaneler: `Pandas`: Veri temizleme ve manipülasyon.
    * `Matplotlib` & `Seaborn`: Şut haritası ve saha çizimi.
    * `Plotly`: İnteraktif görselleştirme (opsiyonel).

 Analiz Kapsamı
* Koordinat Sistemi: `LOC_X` ve `LOC_Y` verileri kullanılarak şutların sahadaki tam konumları belirlenmiştir.
* Yoğunluk Analizi: Oyuncunun hangi bölgelerden (Rim, Midrange, Corner 3) daha fazla atış denediği görselleştirilmiştir.
* Verimlilik (FG%): Atış türü (Dunk, Layup, Jump Shot) bazında isabet oranları karşılaştırılmıştır.

 Öne Çıkan Bulgular
* Potaya yakın bölgelerde (Rim) isabet yüzdesi kariyer genelinde en yüksek seviyededir.
* Modern NBA trendlerine paralel olarak, orta mesafe (Midrange) atışlarının yerini daha seçici üçlük denemelerine bıraktığı gözlemlenmiştir.

 Dosyalar
* `LeBron_James_Shot_Analysis.ipynb`: Analiz ve görselleştirme kodlarının bulunduğu Jupyter Notebook.
* [Proje Raporu (Word/PDF)](./Lebron%20James%20Python%20ile%20%C5%9Eut%20haritas%C4%B1.docx): Analizin hikayeleştirilmiş anlatımı ve detaylı yorumlar.

---
Hazırlayan: Büşra Sarı  
Spor Analisti Adayı | Hacettepe Üniversitesi İstatistik

[ENG]

King James: Career Shot Chart Analysis with Python

This project visualizes the "Shot Profile" of LeBron James using career data. By mapping coordinates to a virtual court, we analyze his efficiency zones and career-long scoring evolution.

Features
* Spatial Visualization: Mapping `LOC_X` and `LOC_Y` coordinates to generate high-fidelity shot charts.
* Efficiency Analysis: Calculating Field Goal Percentage (FG%) across different court zones (Rim, Midrange, Corner 3).
* Storytelling: Using data to explain how LeBron's game transitioned from a high-volume driver to a selective perimeter threat.

Tech Stack
* Language: Python
* Libraries: Pandas (Data Wrangling), Matplotlib & Seaborn (Static Visualization), Plotly (Interactive Charts).

Strategic Findings
* Rim Dominance: Highest efficiency maintained at the rim throughout his career.
* Zone Selection: Strategic shift towards "Above-the-break" 3s and high-value rim attempts, minimizing long 2-pointers.

---
Author: Büşra Sarı  
Data Storyteller & Basketball Analyst
