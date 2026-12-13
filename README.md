<p align="center">
  <img src="assets/banner.svg" alt="Yiğit Özçelik — Computer Engineering @ Ankara University" width="100%">
</p>

<p align="center">
  <a href="https://yigitozc.github.io"><img src="https://img.shields.io/badge/Portfolio-14181f?style=for-the-badge&logo=githubpages&logoColor=F6E09B" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/yi%C4%9Fit-%C3%B6z%C3%A7elik-386645382"><img src="https://img.shields.io/badge/LinkedIn-14181f?style=for-the-badge&logo=linkedin&logoColor=F6E09B" alt="LinkedIn"></a>
  <a href="mailto:yigitozcelik88@gmail.com"><img src="https://img.shields.io/badge/Email-14181f?style=for-the-badge&logo=gmail&logoColor=F6E09B" alt="Email"></a>
  <a href="https://yigitozc.github.io/assets/Ahmet_Yigit_Ozcelik_CV_TR_ATS.pdf"><img src="https://img.shields.io/badge/CV-14181f?style=for-the-badge&logo=readdotcv&logoColor=F6E09B" alt="CV"></a>
</p>

<p align="center">
  🇬🇧 English · <a href="#-türkçe">🇹🇷 Türkçe</a>
</p>

## 👋 About me

I am a second-year **Computer Engineering** student at **Ankara University**, working on **autonomous ground vehicles** and the software that lets perception, localization and planning run together on a real platform. What interests me most is the engineering that makes these systems dependable: clear interfaces between modules, repeatable tests and simulations that reflect the field. I also build web applications and take an active part in student communities at my university.

```python
class Yigit:
    location  = "Ankara, Türkiye"
    studying  = "Computer Engineering @ Ankara University"
    focus     = ["autonomous ground vehicles", "robot simulation", "web applications"]
    languages = {"Turkish": "native", "English": "limited working", "Japanese": "elementary"}
```

**What I build with**

| | |
|---|---|
| **Python** | ROS 2 nodes and simulation tooling: Gazebo model generators from STEP and Blender sources, an infinite-seed Gazebo test field with batch scoring, Lanelet2 to OpenDRIVE map generation, a CARLA bridge with a 1:1 vehicle physics profile |
| **C++** | Gazebo plugins for track-to-ground contact and sliding obstacles in the UGV simulation |
| **ROS 2** | Autonomous bus-stop manoeuvre and the Robotaxi stack architecture; ROS 2 packages, launch files, RViz setups and mission chains for the UGV simulations |
| **TypeScript · React** | Frontend of the MTA tracking platform across 17 merged PRs: Keycloak PKCE sign-in, TanStack Router and Query, React Hook Form with Zod, Vitest and Playwright tests |
| **JavaScript · Canvas** | Library-free lidar ray casting, occupancy grid, A* replanning and path tracking on my portfolio site |
| **Blender** | Vehicle models kept in sync with Gazebo, textured track surfaces for CARLA |

## 🎓 Education

| | |
|---|---|
| <img src="https://img.shields.io/badge/2025_→_now-0f1b33?style=flat-square" alt="2025 to now"> | **Ankara University**: B.Sc. Computer Engineering · GPA 3.23 |

## 💼 Experience

**National Technology Workshop (MTA)**<br>
*Workshop tracking system · Frontend development · Sep 2026 – present*

Frontend of the workshop tracking platform, a React and TypeScript PWA, across 17 merged pull requests: Keycloak (OIDC, PKCE) sign-in and Gateway API client, student catalog, request, loan and return flows, staff area for product management, approval and hand-over, coordinator account approval and role assignment, notification inbox, Excel import preview with row-level validation; tested with Vitest and Playwright in GitHub Actions CI.

## 🏁 Competitions

**TEKNOFEST 2026 Robotaxi Passenger Autonomous Vehicle Competition**<br>
*Ready-made vehicle category · Team AUtomotion-R · Finalist*

An end-to-end autonomy stack for the BEE1 passenger vehicle, built for static and dynamic traffic scenarios on a closed track. The source code is private.

| | |
|---|---|
| **My role** | Started on the autonomous bus-stop manoeuvre (stop sign detection, entering the bay, IMU-confirmed full stop, rejoining the lane), later grew to cover the architecture of the whole system |
| **Perception** | Lane detection with a CLRerNet model fine-tuned on track data, traffic sign and light detection with YOLO, Velodyne lidar processing per zone around the vehicle |
| **Localization** | Map-frame pose from an Xsens MTi GNSS/INS unit, supported by wheel odometry |
| **Planning** | A* routing between map zones, Lanelet2 centre-line following, behaviour tree for overtaking and parking |
| **Control** | Lane following and overtaking controller, the only node writing to the vehicle's CAN bus |
| **Deployment** | ROS 2 Foxy in a single GPU Docker image, with a simulation bridge and per-day scenario tests |

## 🚀 Projects

**Active projects · 2026** (source code not public)

| Project | Work | Stack |
|---|---|---|
| **Unmanned Ground Vehicle (İKA)** | Team captain, simulation: ROS 2 Gazebo package for ATV and tracked variants, Python STEP/Blender model generators, C++ Gazebo plugins, 3D LiDAR and camera placement checked by ray-occlusion analysis | ROS 2, Gazebo, C++, Python, Blender |
| **Advanced Autonomous Systems** | Simulation and route planning: ATV adapted to the spec in Gazebo (5.48 kg vs 10 kg, 15° ramps), infinite-seed rubble-course test field scored in batch runs | ROS 2, Gazebo, RViz, Blender, Python, Hybrid A* |
| **Swarm UAV** | Active 2026 project | |
| **Polar Research** | Team captain, TÜBİTAK polar research | |
| **Robotaxi: Ready-made Vehicle** | Simulation and vehicle kinematics: CARLA–ROS 2 bridge with a 1:1 BEE1 physics profile, CARLA map from Lanelet2 as OpenDRIVE (243 roads, 1.3 cm RMS), surfaces textured in Blender | CARLA, ROS 2, Python, Lanelet2, Blender |

**Web projects**

<table>
<tr>
<td width="50%" valign="top">

### 🧰 [MTA Workshop Inventory](https://github.com/yigitozc/mta-atolye-takip)
Inventory and request system for the National Technology Workshop. Students request parts, and coordinators approve and hand them out. 

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

</td>
<td width="50%" valign="top">

### 🗺️ [Personal portfolio website](https://github.com/yigitozc/yigitozc.github.io)
[yigitozc.github.io](https://yigitozc.github.io), plain HTML, CSS and JavaScript: canvas simulation of frontier exploration with lidar ray casting, an occupancy grid and A* replanning; bilingual with light and dark themes; GitHub Actions job rendering my activity radar via GraphQL; CV generated with Python and headless Chrome.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

</td>
</tr>
</table>

**Other projects** (source code not public)

- **Edge AI Perception Pod**: HackAntarktika project, an edge AI perception module for polar field conditions

## 🛠️ Tech stack

| | |
|---|---|
| **Languages** | <img src="https://skillicons.dev/icons?i=python,cpp,java,js,html,css" alt="Python, C++, Java, JavaScript, HTML, CSS"> |
| **Robotics & simulation** | <img src="https://skillicons.dev/icons?i=ros,opencv,blender" alt="ROS, OpenCV, Blender"> ![Gazebo](https://img.shields.io/badge/Gazebo-F58113?style=flat-square) ![CARLA](https://img.shields.io/badge/CARLA-0f1b33?style=flat-square) ![RViz](https://img.shields.io/badge/RViz-0f1b33?style=flat-square) ![YOLO](https://img.shields.io/badge/YOLO-111F68?style=flat-square) |
| **Tools** | <img src="https://skillicons.dev/icons?i=linux,ubuntu,docker,git,github,vscode,maven" alt="Linux, Ubuntu, Docker, Git, GitHub, VS Code, Maven"> |

## 🌍 Languages

| Language | Level |
|---|---|
| 🇹🇷 Turkish | Native |
| 🇬🇧 English | Limited working proficiency |
| 🇯🇵 Japanese | Elementary proficiency |

## 📜 Certifications

- **November Break Training**: TÜBİTAK National Technology Workshops, Ankara University · *16–22 Nov 2026* · certificate of appreciation for taking part as an instructor
- **Programming with Python**: MATHCOM · Ankara University · *Nov 2025*

## 🤝 Active communities

- **CORE Student Community**, Ankara University · Board Member · *2025 – present*

## 📡 Activity

<p align="center">
  <img src="assets/activity.svg" alt="Contribution radar: one ring per weekday, one spoke per week" width="100%">
</p>

---

## 🇹🇷 Türkçe

<details>
<summary><b>Türkçe özet için tıkla</b></summary>

<br>

Ankara Üniversitesi Bilgisayar Mühendisliği ikinci sınıf öğrencisiyim. Otonom kara araçları ve algı, konumlama ve planlama katmanlarının gerçek bir araç üzerinde birlikte çalışmasını sağlayan yazılımlar üzerine çalışıyorum. Bu sistemlerde beni en çok, onları güvenilir kılan mühendislik ilgilendiriyor: modüller arasında net arayüzler, tekrarlanabilir testler ve sahayı doğru yansıtan simülasyonlar. Bunun yanında web uygulamaları geliştiriyor, üniversitemdeki öğrenci topluluklarında aktif olarak yer alıyorum.

**Eğitim:** Ankara Üniversitesi, Bilgisayar Mühendisliği (2025 → devam ediyor) · Ortalama 3.23

**Neyle ne yaptım**
- **Python**: ROS 2 düğümleri ve simülasyon araçları (STEP/Blender'dan Gazebo model üreticileri, sonsuz tohumlu Gazebo test sahası, Lanelet2'den OpenDRIVE harita, 1:1 fizik profilli CARLA köprüsü)
- **C++**: İKA simülasyonunda palet teması ve kayar engeller için Gazebo eklentileri
- **ROS 2**: Robotaksi'de otonom durak manevrası ve sistem mimarisi; İKA simülasyonları için ROS 2 paketleri, launch dosyaları ve görev zincirleri
- **TypeScript · React**: 17 birleştirilmiş PR ile MTA takip platformunun frontend'i (Keycloak PKCE, TanStack, Zod, Vitest, Playwright)
- **JavaScript · Canvas**: portfolyo sitemdeki kütüphanesiz LiDAR ışın izleme, doluluk ızgarası ve A* simülasyonu
- **Blender**: Gazebo ile eşitlenen araç modelleri, CARLA için dokulu pist yüzeyleri

**Deneyim**
- **Milli Teknoloji Atölyesi (MTA)** (Eylül 2026 – devam ediyor): atölye takip platformunun React ve TypeScript PWA frontend'i, 17 birleştirilmiş PR: Keycloak girişi, öğrenci kataloğu, talep/ödünç/iade akışları, personel alanı, koordinatör onayı ve rol ataması, bildirim kutusu, Excel içe aktarma önizlemesi; Vitest ve Playwright testleri

**Katıldığım yarışmalar**
- **TEKNOFEST 2026 Robotaksi Binek Otonom Araç Yarışması** (hazır araç kategorisi, AUtomotion-R, finalist): BEE1 binek aracı için uçtan uca otonom sürüş yazılımı. CLRerNet ile şerit algılama, YOLO ile trafik işareti ve ışık tespiti, Velodyne LiDAR ile engel algılama, Xsens MTi GNSS/INS ile konumlama, Lanelet2 ve davranış ağacı ile planlama; ROS 2 Foxy ve Docker. İşe otonom durak manevrasıyla başladım, sonrasında sistemin tüm mimarisine hâkim oldum. Kaynak kodu paylaşılmıyor.

**Aktif projeler · 2026** (kaynak kodu paylaşılmıyor)
- **İnsansız Kara Aracı (İKA)**: takım kaptanı, simülasyon; ATV ve paletli varyantlar için ROS 2 Gazebo paketi, STEP/Blender model üreticileri, C++ Gazebo eklentileri, ışın kapanma analiziyle doğrulanan 3D LiDAR ve kamera yerleşimi
- **İleri Otonom Sistemler**: simülasyon ve rota planlama; ATV'nin şartnameye uyarlanması (10 kg sınırına karşı 5,48 kg, 15° rampa) ve toplu koşularla puanlanan sonsuz tohumlu moloz parkuru
- **Sürü İHA**
- **Kutup Araştırmaları**: takım kaptanı, TÜBİTAK kutup araştırmaları
- **Robotaksi Hazır Araç**: simülasyon ve araç kinematiği; 1:1 BEE1 fizik profilli CARLA–ROS 2 köprüsü, Lanelet2'den OpenDRIVE harita (243 yol, 1,3 cm RMS), Blender'da dokulu yüzeyler

**Web projeleri**
- **[MTA Atölye Malzeme Takip Sistemi](https://github.com/yigitozc/mta-atolye-takip)**: öğrencilerin malzeme talep ettiği, koordinatörlerin onaylayıp teslim ettiği web uygulaması
- **[Kişisel portfolyo sitesi](https://yigitozc.github.io)**: saf HTML, CSS ve JavaScript; LiDAR ışın izleme, doluluk ızgarası ve A* ile keşif simülasyonu, GraphQL ile aktivite radarı çizen GitHub Actions işi, Python ve headless Chrome ile üretilen CV

**Diğer projeler** (kaynak kodu paylaşılmıyor)
- **Edge AI Otonom Algı Podu**: HackAntarktika projesi; kutup saha koşulları için uç yapay zekâ tabanlı algı modülü

**Diller:** Türkçe (ana dil) · İngilizce (sınırlı mesleki yeterlilik) · Japonca (başlangıç)

**Sertifikalar:** Kasım Ara Tatili Eğitimi, TÜBİTAK Milli Teknoloji Atölyeleri, Ankara Üniversitesi (16–22 Kasım 2026; eğitmen olarak katılım için teşekkür belgesi) · MATHCOM Python ile Programlama Eğitimi, Ankara Üniversitesi (Kasım 2025)

**Aktif olarak görev aldığım topluluklar**
- **CORE Öğrenci Topluluğu**, Ankara Üniversitesi: Yönetim Kurulu Üyesi (2025 – devam ediyor)

📫 Bana [LinkedIn](https://www.linkedin.com/in/yi%C4%9Fit-%C3%B6z%C3%A7elik-386645382) veya [e-posta](mailto:yigitozcelik88@gmail.com) ile ulaşabilirsin.

</details>
