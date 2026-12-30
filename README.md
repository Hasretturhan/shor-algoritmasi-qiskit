# Shor Algoritması ile Çarpanlara Ayırma (Qiskit)

4 ve 6 bitlik yarı asal sayıların Shor algoritmasıyla çarpanlarına ayrılması. Fırat Üniversitesi Kuantum Bilişimi yüksek lisans dersi final ödevi.

- **N=15:** Qiskit Aer simülatörü ve gerçek cihaz (`ibm_kingston`)
- **N=33, 35, 39, 51, 55, 57:** Qiskit Aer simülatörü

## Sonuçlar

| N | Çarpanlar | a | r | Kübit | Derinlik | CNOT |
|---|---|---|---|---|---|---|
| 15 | 3 × 5 | 7 | 4 | 12 | 1.418 | 522 |
| 33 | 3 × 11 | 28 | 10 | 18 | 147.213 | 49.779 |
| 35 | 5 × 7 | 23 | 12 | 18 | 147.147 | 49.739 |
| 39 | 3 × 13 | 5 | 4 | 18 | 24.542 | 8.407 |
| 51 | 3 × 17 | 7 | 16 | 18 | 49.030 | 16.649 |
| 55 | 5 × 11 | 41 | 10 | 18 | 147.230 | 49.757 |
| 57 | 3 × 19 | 47 | 18 | 18 | 147.263 | 49.779 |

`a` rastgele seçildiği için 6 bitlik sonuçlar her çalıştırmada değişebilir.

**Gerçek cihaz (N=15, 7 kübit, 4096 atış):** Atışların %97,4'ü beklenen dört sonuçta çıktı, %47,8'i r = 4 değerini verdi. Devre, r önceden bilinerek küçültülmüştür.

## Çalıştırma

```bash
pip install qiskit qiskit-aer qiskit-ibm-runtime matplotlib pylatexenc
```

Not defterindeki hücreleri sırayla çalıştırın. Gerçek cihaz bölümü için IBM Quantum API anahtarı gerekir.
