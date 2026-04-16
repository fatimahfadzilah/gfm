# gfm
# SIMULASI GFM CONTROL PAPER

Simulasi dilakukan berdasarkan paper
"Real-TimeSimulation and Hardware-in-the-Loop Testing Using Typhoon HIL" oleh Saurabh Mani Tripathi dan Francisco M. Gonzalez-Longatt

<img width="1165" height="447" alt="image" src="https://github.com/user-attachments/assets/bf51d356-74bf-4deb-b46a-ea914e466005" />

Pada paper menggunakan 3 jenis control yaitu droop, VSM, dan Sync. Pada percobaan ini saya melakukan control VSM.

Gambar berikut ini merupakan implementasi dari kontrol tegangan dan arus.
<img width="818" height="430" alt="image" src="https://github.com/user-attachments/assets/e96d0539-864d-46d4-98b3-33c3fd239fc0" />

Untuk power controllers pada VSM adalah sebagai berikut
<img width="795" height="404" alt="image" src="https://github.com/user-attachments/assets/05f37ad9-fc9c-4322-822d-e4c398264b57" />

Simulasi dilakukan dengan parameter yang sama dengan paper. Skenario dilakukan dengan Load 2 connected ketika t= 0.5 s. 

# 1. Parameter Sistem

Parameter utama inverter yang digunakan dalam simulasi ditunjukkan pada tabel berikut.

| Parameter | Simbol | Nilai |
|----------|--------|------|
| Frekuensi switching | fs | 10 kHz |
| Tegangan DC-link | Vdc | 1500 V |
| Resistansi filter | Rf | 2.1 × 10⁻³ Ω |
| Induktansi filter | Lf | 100 µH |
| Kapasitansi filter | Cf | 2500 µF |

---

# 2. Perancangan LC Filter

## 2.1 Perhitungan Induktor (Lf)

Nilai induktor biasanya ditentukan berdasarkan *ΔI*.

# Perhitungan Arus Listrik dari Daya dan Tegangan

## Diketahui

| Parameter    | Nilai    |
| ------------ | -------- |
| Daya (P)     | 1.8 MW   |
| Tegangan (VLL) | 400 V    |
| Arus (I)     | ?        |

## Rumus Dasar

Untuk sistem **3-fasa**, daya nyata \(P\) dan arus \(I\) berhubungan dengan tegangan line-to-line \(V\) sebagai berikut:

Untuk sistem **3-fasa**, hubungan daya nyata \(P\) dan arus \(I\) dengan tegangan line-to-line \(V\) adalah:

$$ **P = √3 × V × I × cosφ** $$

Jika diasumsikan faktor daya **cosφ = 1** (beban resistif murni):

$$ **I = P / (√3 × V × cosφ)** $$

Arus nominal sistem 3-fasa dengan daya 1.8 MW dan tegangan 400 V adalah **≈ 2.6 kA**.

## Persamaan ripple arus pada inverter tiga fasa

L = Vdc / (6 fs ΔI)

ΔI = 10% * 2.6kA = 260 A

dimana:

- Vdc = tegangan DC-link
- fs = frekuensi switching
- ΔI = ripple arus

Biasanya ripple arus dipilih sekitar **10–20% dari arus nominal inverter**.

maka

$$ Lf = 1500 / (6 × 10000 × 250) $$

$$ Lf = 1500 / 15000000 $$ 

$$ Lf = 1 × 10⁻⁴ H $$

$$ Lf = 100 × 10⁻⁶ H $$


---

## 2.2 Perhitungan Kapasitor (Cf)

Kapasitor ditentukan berdasarkan **frekuensi resonansi LC filter**.

Frekuensi resonansi LC diberikan oleh

$$ fr = 1 / (2π√(LC)) $$

Dalam desain inverter biasanya digunakan aturan:

10 fgrid < fr < 0.5 fs

dimana:

- fgrid = frekuensi jaringan (50 Hz)
- fs = frekuensi switching

Dengan menggunakan nilai

Lf = 100 µH

maka diperoleh nilai kapasitansi sekitar

Cf ≈ 2500 µF

Nilai ini memastikan harmonisa switching dapat diredam tanpa mengganggu kestabilan kontrol tegangan.

---

# 3. Parameter Virtual Synchronous Machine (VSM)

Metode **Virtual Synchronous Machine (VSM)** bertujuan meniru dinamika generator sinkron menggunakan inverter.

Model dinamika VSM didasarkan pada **persamaan swing generator**:

$$ Tacel (dω/dt) = Pref − P − Kd(ω − ω0) $$

dimana:

- Tacel = konstanta percepatan virtual
- Kd = koefisien redaman
- Pref = daya referensi
- P = daya terukur
- ω = frekuensi sudut
- ω0 = frekuensi nominal

---

## 3.1 Konstanta Percepatan (Tacel)

Konstanta percepatan ditentukan berdasarkan batas maksimum **ROCOF (Rate of Change of Frequency)**.

Persamaan yang digunakan adalah

$$ Tacel = (PLoad,1 − Pmax,VSC) / (dω/dt|max) $$

Karena hubungan antara frekuensi dan frekuensi sudut adalah

ω = 2πf

maka persamaan menjadi

$$ Tacel = (PLoad,1 − Pmax,VSC) / (2π (df/dt|max)) $$

dimana:

- PLoad,1 = daya beban pada kondisi awal
- Pmax,VSC = daya maksimum inverter
- df/dt|max = batas maksimum ROCOF

Nilai Tacel menentukan **seberapa cepat frekuensi inverter berubah ketika terjadi ketidakseimbangan daya**.

# Perhitungan Tacel (Virtual Inertia) pada Inverter VSM

| Parameter | Nilai |
|-----------|-------|
| Load 1 Power, $P_{Load,1}$ | 1.796 MW |
| Maximum Converter Power, $P_{max,VSC}$ | 2.155 MW |
| ROCOF Maksimum, | 1.43 Hz/s |


Power imbalance:

$$
\Delta P = P_{Load,1} - P_{max,VSC}
$$

$$
\Delta P = 1.796 - 2.155 = -0.359\ \text{MW}
$$

Magnitudo power imbalance:

$$
|\Delta P| = 0.359\ \text{MW} = 3.59 \times 10^5\ \text{W}
$$


Hubungan antara ROCOF ($df/dt$) dan perubahan sudut frekuensi ($d\omega/dt$):

$$
\frac{d\omega}{dt}\Big|_{max} = 2 \pi \cdot \frac{df}{dt}\Big|_{max}
$$

Substitusi nilai:

$$
\frac{d\omega}{dt}\Big|_{max} = 2 \pi \cdot 1.43 \approx 8.98\ \text{rad/s}^2
$$


Persamaan Tacel:

$$
T_{acel} = \frac{|\Delta P|}{\left(\frac{d\omega}{dt}\right)_{max}}
$$

Substitusi nilai:

$$
T_{acel} = \frac{3.59 \times 10^5}{8.98} \approx 3.9987 \times 10^4
$$

Persamaan ini menyatakan:

$$
ROCOF = \frac{\Delta P}{T_{acel}}
$$

Artinya:

- Semakin besar $T_{acel}$, perubahan frekuensi semakin lambat.
- $T_{acel}$ berfungsi sebagai **virtual inertia** pada inverter grid-forming.
- Tujuannya: **ROCOF tidak terlalu besar** sehingga sistem microgrid tetap stabil.
Pendekatan ini meniru **inertia generator sinkron** pada inverter sehingga sistem microgrid memiliki **respon frekuensi yang stabil**.
---

## 3.2 Koefisien Redaman (Kd)

Koefisien redaman menentukan hubungan antara **deviasi frekuensi dan perubahan daya aktif**.

Nilai Kd dihitung menggunakan persamaan

$$ Kd = (Pmax,VSC − PLoad,1) / (ω0 − ωmin) $$

dimana:

- ω0 = frekuensi sudut nominal
- ωmin = frekuensi minimum

| Parameter | Nilai |
|-----------|-------|
| Frekuensi nominal, $f_0$ | 60 Hz → $\omega_0 = 2 \pi f_0 \approx 377\ \text{rad/s}$ |
| Frekuensi minimum, $f_{min}$ | 59.5 Hz → $\omega_{min} = 2 \pi f_{min} \approx 373.85\ \text{rad/s}$ |
| Daya beban, $P_{set} = P_{Load,1}$ | 1.796 MW |
| Daya maksimum inverter, $P_{max,VSC}$ | 2.155 MW |

---

## Hitung Selisih Frekuensi

Selisih frekuensi sudut:

$$
\Delta \omega = \omega_0 - \omega_{min}
$$

$$
\Delta \omega = 377 - 373.85 = 3.14\ \text{rad/s}
$$

---

## Hitung Selisih Daya

Selisih daya antara inverter dan beban:

$$
\Delta P = P_{max,VSC} - P_{Load,1}
$$

$$
\Delta P = 2.155 - 1.796 = 0.359\ \text{MW}
$$

$$
\Delta P = 3.59 \times 10^5\ \text{W}
$$

---

## Perhitungan Koefisien Redaman \(K_d\)

Persamaan Kd:

$$
K_d = \frac{\Delta P}{\Delta \omega}
$$

Substitusi nilai:

$$
K_d = \frac{3.59 \times 10^5}{3.14} \approx 1.14 \times 10^5
$$

Parameter ini menentukan **kemiringan karakteristik droop frekuensi terhadap daya**.

---

# 4. Kendali Inner Loop (Current Control)

Inner loop digunakan untuk mengendalikan **arus inverter** agar dapat mengikuti referensi arus yang diberikan oleh outer loop.


Model arus pada filter induktor:

$$
L \frac{di}{dt} + R i = v_{inv} - v_{grid}
$$

Transfer function sistem:

$$
G(s) = \frac{1}{L s + R}
$$

Controller PI:

$$
G_c(s) = K_p + \frac{K_i}{s}
$$

### 4.1 Penentuan Bandwidth

Bandwidth inner loop dipilih **sekitar 1/10 frekuensi switching**:

$$
f_{bw, current} \approx \frac{f_s}{10} = \frac{10 \text{ kHz}}{10} = 1 \text{ kHz}
$$

$$
\omega_{bw} = 2 \pi f_{bw} \approx 2 \pi \cdot 1000 \approx 6283 \text{ rad/s}
$$

### 4.2 Perhitungan Kp dan Ki

Untuk sistem first-order:

$$
K_p = L \cdot \omega_{bw}, \quad K_i = R \cdot \omega_{bw}
$$

Substitusi nilai:

- $$\(L = 100 \mu H = 0.0001\ H\)  $$
- $$\(R = 2.1\ m\Omega = 0.0021\ \Omega\) $$

$$
K_p = 0.0001 \times 6283 \approx 0.628
$$

$$
K_i = 0.0021 \times 6283 \approx 13.2
$$

> Nilai ini dapat dituning lebih lanjut untuk mencapai respon arus yang stabil.

---

Parameter controller dipilih agar respon arus cukup cepat dan stabil.

| Parameter | Nilai |
|----------|------|
| Kp current | 0.20 |
| Ki current | 4.14 |

Bandwidth inner loop biasanya dipilih sekitar **1/10 dari frekuensi switching**.

---

# 5. Kendali Outer Loop (Voltage Control)

Outer loop bertugas mengendalikan **tegangan output inverter**.

Model tegangan pada kapasitor filter:

$$
C \frac{dv}{dt} = i
$$

Transfer function:

$$
G_v(s) = \frac{1}{C s}
$$

Controller PI:

$$
G_v(s) = K_{pv} + \frac{K_{iv}}{s}
$$

### 5.1 Penentuan Bandwidth

Bandwidth outer loop dipilih **lebih lambat dibanding inner loop**, misal:

$$
f_{bw, voltage} \approx \frac{f_{bw, current}}{10} = 100\ \text{Hz}
$$

$$
\omega_{bw} = 2 \pi f_{bw, voltage} \approx 628\ \text{rad/s}
$$

### 5.2 Perhitungan Kpv dan Kiv

Untuk sistem integrator:

$$
K_{pv} = C \cdot \omega_{bw}, \quad K_{iv} = \omega_{bw}^2
$$

Substitusi nilai:

- \(C = 2500 \mu F = 0.0025\ F\)

$$
K_{pv} = 0.0025 \times 628 \approx 1.57
$$

$$
K_{iv} = 628^2 \approx 394,000
$$

> Kiv bisa disesuaikan berdasarkan skala tegangan simulasi; nilai referensi paper ≈ 374.59.


Parameter yang digunakan dalam simulasi adalah

| Parameter | Nilai |
|----------|------|
| Kpv | 1.673 |
| Kiv | 374.59 |

Bandwidth voltage loop dibuat **lebih lambat dibanding current loop** agar sistem tetap stabil.

---

# 6. Struktur Kendali Sistem

Struktur kendali inverter terdiri dari beberapa lapisan kontrol:

1. Kontrol daya berbasis **Virtual Synchronous Machine**
2. **Outer loop** pengendalian tegangan
3. **Inner loop** pengendalian arus
4. Modul **PWM inverter**

Struktur bertingkat ini memastikan respon sistem yang stabil dan cepat terhadap perubahan beban.

---

# 7. Jenis Model Inverter

Model inverter yang digunakan dalam simulasi adalah **PWM switching model**

- adanya **frekuensi switching (10 kHz)**
- penggunaan **LC filter untuk meredam harmonisa switching**

---

# 8. Hasil

Pendekatan ini memungkinkan inverter berperilaku menyerupai generator sinkron serta tetap stabil dalam sistem microgrid.
Hasil simulasi didapatkan sebagai berikut : 
<img width="1536" height="724" alt="PQf" src="https://github.com/user-attachments/assets/3449a063-518d-48b0-b467-ad1959098185" /><img width="1536" height="724" alt="PLOTVSET" src="https://github.com/user-attachments/assets/c8168700-1f93-440d-8a94-b3b01c5409d9" />

Terlihat bahwa hasil sudah hampir sama dengan paper rujukan
<img width="578" height="365" alt="image" src="https://github.com/user-attachments/assets/fa5efbef-5264-42bc-ae5a-956c686e47cc" />
<img width="558" height="363" alt="image" src="https://github.com/user-attachments/assets/85772899-864c-4c96-ac41-8a65e68ca4d9" />

**Sumber :**
[real-time-simulation-and-hardware-in-the-loop-testing-using-typhoon-hil-9819902231-9789819902231_compress.pdf](https://github.com/user-attachments/files/25286730/real-time-simulation-and-hardware-in-the-loop-testing-using-typhoon-hil-9819902231-9789819902231_compress.pdf)
