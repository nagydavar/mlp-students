# Student Performance Prediction - PyTorch MLP

Ez a tároló egy egyetemi gépi tanulás kurzus keretében készült projektet tartalmaz, amely a diákok iskolai teljesítményét elemzi és becsüli meg neurális hálók segítségével.

## 🚀 Projekt Áttekintés
A feladat célja egy **Multi-layer Perceptron (MLP)** típusú neuronháló betanítása és kiértékelése két különböző feladaton:
1.  **Regresszió:** Az év végi jegyek (0-20) pontos becslése a diákok szociális és pénzügyi háttere alapján.
2.  **Klasszifikáció:** A diákok három kategóriába (gyengén, közepesen és jól teljesítő) való besorolása.

## 📊 Adatbázis
Az adatok az **UCI Machine Learning Repository**-ból származnak (Student Performance Dataset). Az elemzés 33 (majd az adatfeldolgozás után 36) attribútumot tartalmaz, mint például:
*   Iskolai és családi háttér
*   Tanulmányi szokások
*   Szabadidő és alkoholfogyasztás
*   Hiányzások száma

## 🛠️ Alkalmazott Technológiák
*   **Python 3**
*   **PyTorch**: A neuronháló felépítéséhez és betanításához.
*   **NumPy**: Adatfeldolgozáshoz és a hiányzó értékek (NaN) kezeléséhez.
*   **Matplotlib**: A tanítási folyamat (Loss) és a konfúziós mátrix vizualizációjához.
*   **Scikit-learn**: Kiértékelési metrikákhoz.

## 📈 Főbb Eredmények
*   **Adattisztítás:** Hiányzó adatok kezelése jelzőváltozók (indicator variables) bevezetésével.
*   **Modell architektúra:** 3 rétegű teljesen összekötött háló ReLU aktivációs függvényekkel.
*   **Optimalizáció:** Adam optimizer, Cross-Entropy és MSE költségfüggvények, Early Stopping technika a túltanulás elkerülésére.

## 📂 Fájlok
*   `*.ipynb`: A megoldást tartalmazó Jupyter Notebook.
*   `tester.py`: Automatikus tesztelő szkript a részfeladatok ellenőrzéséhez. (Nem általam készült)
