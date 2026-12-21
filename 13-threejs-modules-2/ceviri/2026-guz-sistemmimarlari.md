> **Uyarı:** Bu içerik, SCÜ Şarkışla UBYO Web Programlama dersi kapsamında tamamen eğitim amaçlı çevrilmiş ve derlenmiştir. Orijinal dokümantasyon kaynakları ([threejs.org/manual](https://threejs.org/manual/)) MIT lisansına tabidir. Bu çalışmanın hiçbir ticari amacı yoktur.

# Çeviri: Three.js Manual — Tarayıcıda 3D Render Süreçleri ve Görsellik, 2. Grup

**Konu:** 02 - Visuals & Rendering (Materials, Textures) + Environment (Lights, Cameras) + Responsiveness (Responsive Design)  
**Takım:** 2. Grup — 2026 Güz  
**Kaynak:** [Three.js Manual](https://threejs.org/manual/#en/)  
**Lisans:** MIT Lisansı, © Three.js Contributors. Bu belge, Three.js Manual dokümantasyonunun derlenmiş Türkçe çeviri ve rehberidir.

> **Çeviri hakkında:** Her bölüm, Three.js resmi kılavuzundaki orijinal anlatımı, parametre tablolarını, kod örneklerini ve mimari açıklamaları içerecek biçimde Türkçeleştirilmiştir. Teknik terimlerin İngilizce karşılıkları ilk geçtikleri yerde parantez içinde belirtilmiştir.

<a id="icindekiler"></a>

## İçindekiler

Aşağıdaki tablo, bu grupta yer alan konuların **Three.js Manual üzerindeki karşılıklarını** ve işlenen modülleri gösterir. Başlıklara tıklayarak ilgili makaleye gidebilirsiniz.

| No | Çeviri (Türkçe Başlık) | Orijinal Başlık (Manual) | Modül |
|---|---|---|---|
| 1 | [Duyarlı Tasarım (Responsive Design)](#makale-1) | [Responsive Design](https://threejs.org/manual/#en/responsive) | Responsiveness |
| 2 | [Materyaller (Materials)](#makale-2) | [Materials](https://threejs.org/manual/#en/materials) | Visuals & Rendering |
| 3 | [Kaplamalar ve Dokular (Textures)](#makale-3) | [Textures](https://threejs.org/manual/#en/textures) | Visuals & Rendering |
| 4 | [Işıklar ve Aydınlatma Türleri (Lights)](#makale-4) | [Lights](https://threejs.org/manual/#en/lights) | Environment |
| 5 | [Kameralar ve Kontroller (Cameras)](#makale-5) | [Cameras](https://threejs.org/manual/#en/cameras) | Environment |

---

<a id="makale-1"></a>

## Makale 1: Duyarlı Tasarım (Responsive Design)

> 📄 **Bu bölüm, Three.js dokümantasyonundaki şu makalenin çevirisidir:** [Responsive Design](https://threejs.org/manual/#en/responsive)  
> **Modül:** Responsiveness (Ekran Boyutuna Göre Render Ayarları)

Web siteleri her boyuttaki ekranda çalışabilmelidir: masaüstü monitörler, dizüstü bilgisayarlar, tabletler ve akıllı telefonlar. Three.js uygulamanızı tarayıcı penceresine göre duyarlı (responsive) hale getirmek, 3D grafiklerin doğru oranlarla ve net çizilmesini sağlamak için ilk adımdır.

<table>
  <tbody>
    <tr>
      <th scope="row">Ön koşullar:</th>
      <td>Temel HTML/CSS kutu modeli, JavaScript döngüleri ve Three.js temel sahne yapısı.</td>
    </tr>
    <tr>
      <th scope="row">Öğrenme çıktıları:</th>
      <td>
        <ul>
          <li>Tuval (canvas) iç çözünürlüğü ile CSS görüntüleme boyutu arasındaki farkı anlamak.</li>
          <li>Kameranın en-boy oranını (aspect ratio) dinamik güncellemek.</li>
          <li>Yüksek çözünürlüklü (HD-DPI / Retina) ekranlarda piksel keskinliğini optimize etmek.</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

### Görüntü Neden Bozulur?

Varsayılan bir HTML `<canvas>` öğesi $300 \times 150$ piksel dahili çizim alanına (drawingbuffer) sahiptir. Eğer CSS ile canvas öğesine genişlik ve yükseklik olarak `%100` verirseniz, tarayıcı o $300 \times 150$ piksellik küçük raster görseli alır ve tüm ekrana esnetir. Sonuç:

1. **Görsel Basıklığı / Esnemesi:** Ekran kare değilse geometriler orantısız biçimde ezilir.
2. **Pikselleşme (Bulanıklık):** Çizim arabelleği fiziksel ekran piksellerinden az olduğu için nesneler bulanık görünür.

### Adım 1: CSS ile Tuvali Ekrana Yaymak

Öncelikle HTML sayfasında kaydırma çubuklarını engelleyen ve tuvali tüm pencereye yayan CSS kuralını tanımlarız:

```css
html, body {
  margin: 0;
  height: 100%;
  overflow: hidden;
}

#c {
  width: 100%;
  height: 100%;
  display: block;
}
```

### Adım 2: Çizim Boyutunu CSS Boyutuna Eşitlemek

Tuvalin fiziksel boyutu (`clientWidth` ve `clientHeight`) değiştiğinde, WebGL çizim arabelleğini (`width` ve `height`) güncellememiz gerekir. Bunun için en verimli yol, yeniden boyutlandırma gerekip gerekmediğini denetleyen bir fonksiyon yazmaktır:

```javascript
function resizeRendererToDisplaySize(renderer) {
  const canvas = renderer.domElement;
  const width = canvas.clientWidth;
  const height = canvas.clientHeight;
  const needResize = canvas.width !== width || canvas.height !== height;

  if (needResize) {
    // 3. parametre olan 'false', Three.js'in canvas stiline müdahale etmesini engeller
    renderer.setSize(width, height, false);
  }
  return needResize;
}
```

> [!NOTE]
> `renderer.setSize(width, height, false)` çağrısındaki `false` değeri hayati öneme sahiptir. `false` verilmediğinde Three.js canvas öğesine doğrudan `style="width: ...px; height: ...px"` yazar ve bu durum CSS kurallarınızla çakışmalara yol açabilir.

### Adım 3: Render Döngüsü ve Kamera Matrisi Güncellemesi

Pencere boyutu her değiştiğinde kameranın en-boy oranı (`aspect`) bozulur. Bunu düzeltmek için projeksiyon matrisinin yeniden hesaplanması gerekir:

```javascript
function render(time) {
  if (resizeRendererToDisplaySize(renderer)) {
    const canvas = renderer.domElement;
    camera.aspect = canvas.clientWidth / canvas.clientHeight;
    camera.updateProjectionMatrix(); // Matrisi yeniden hesapla
  }

  renderer.render(scene, camera);
  requestAnimationFrame(render);
}
requestAnimationFrame(render);
```

### Retina ve Yüksek Yoğunluklu (HD-DPI) Ekranlar

Modern telefonlar ve yüksek çözünürlüklü ekranlar bir CSS pikseline 2 veya 3 fiziksel donanım pikseli yerleştirir (`window.devicePixelRatio`). Görüntüyü tam keskinlikte işlemek için boyut fonksiyonu şu şekilde güncellenebilir:

```javascript
function resizeRendererToDisplaySizeHD(renderer) {
  const canvas = renderer.domElement;
  const pixelRatio = window.devicePixelRatio;
  const width = Math.floor(canvas.clientWidth * pixelRatio);
  const height = Math.floor(canvas.clientHeight * pixelRatio);
  const needResize = canvas.width !== width || canvas.height !== height;

  if (needResize) {
    renderer.setSize(width, height, false);
  }
  return needResize;
}
```

> [!WARNING]
> `devicePixelRatio` değerini doğrudan kullanmak mobil cihazlarda GPU yükünü 4 ila 9 kat artırabilir. Batarya tasarrufu ve performans için değeri genellikle `Math.min(window.devicePixelRatio, 2)` ile sınırlandırmak tavsiye edilir.

[⬆ İçindekiler'e dön](#icindekiler)

---

<a id="makale-2"></a>

## Makale 2: Materyaller (Materials)

> 📄 **Bu bölüm, Three.js dokümantasyonundaki şu makalenin çevirisidir:** [Materials](https://threejs.org/manual/#en/materials)  
> **Modül:** Visuals & Rendering (Materyaller)

Materyaller, geometrinin sahne ışıklarıyla nasıl etkileşime gireceğini, rengini, matlığını veya yansıtıcılığını tanımlayan grafik kurallarıdır.

<table>
  <tbody>
    <tr>
      <th scope="row">Ön koşullar:</th>
      <td>Temel 3D geometri ve ışık kavramları.</td>
    </tr>
    <tr>
      <th scope="row">Öğrenme çıktıları:</th>
      <td>
        <ul>
          <li>Farklı ışıklandırma modellerine sahip Three.js materyallerini ayırt etmek.</li>
          <li>Fizik Tabanlı Render (PBR) ilkelerini ve <code>MeshStandardMaterial</code> kullanımını öğrenmek.</li>
          <li>Şeffaflık (transparency) ve iki taraflı çizim (side) ayarlarını yönetmek.</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

### Materyal Karşılaştırma Tablosu

| Materyal Türü | Işık Gerektirir mi? | Performans | Kullanım Alanı |
|---|---|---|---|
| `MeshBasicMaterial` | Hayır | En Hızlı | Düz renkler, tel kafes (wireframe), arayüz elemanları |
| `MeshLambertMaterial` | Evet | Hızlı | Mat, kaba yüzeyler (alçı, taş, kireç) |
| `MeshPhongMaterial` | Evet | Orta | Parlak plastik, cilalı ahşap |
| `MeshStandardMaterial` | Evet | Dengeli | Modern PBR standardı (gerçekçi yüzeyler) |
| `MeshPhysicalMaterial` | Evet | Ağır | Cam, su, araba boyası (kaplama ve geçirgenlik) |

### 1. MeshBasicMaterial (Temel Materyal)

Işık hesaplaması yapmaz. Işıklandırması olmayan sahnelerde ya da performansı en üst düzeyde tutmak istediğinizde tercih edilir:

```javascript
const material = new THREE.MeshBasicMaterial({
  color: 0xff0000,
  wireframe: false
});
```

### 2. MeshLambertMaterial (Dağınık Işık Yansıması)

Köşe (vertex) bazlı dağınık (diffuse) yansıma kullanır. Yüzey üzerinde keskin parlama noktaları (specular highlights) oluşturmaz:

```javascript
const material = new THREE.MeshLambertMaterial({
  color: 0x44aa88
});
```

### 3. MeshPhongMaterial (Noktasal Parlama)

Piksel başına (fragment shader) ışık hesabı yapar. `shininess` parametresi ile pürüzsüz yüzeylerin parlama yoğunluğu ayarlanır:

```javascript
const material = new THREE.MeshPhongMaterial({
  color: 0x2194ce,
  shininess: 150, // Parlama keskinliği (yüksek değer = daha küçük ve parlak nokta)
  specular: 0x111111 // Yansıyan ışığın rengi
});
```

### 4. MeshStandardMaterial (PBR Standardı)

Fiziksel Tabanlı Render (PBR), gerçek dünya optik kurallarını iki ana eksende simüle eder:

1. **`roughness` (Pürüzlülük):** $0.0$ değeri ayna gibi pürüzsüz bir yansıma sağlarken, $1.0$ değeri ışığı tamamen dağıtarak mat bir yüzey oluşturur.
2. **`metalness` (Metaliklik):** $0.0$ ametal (plastik, tahta vb.) yüzeyleri, $1.0$ ise saf metalik yansımayı temsil eder.

```javascript
const pbrMaterial = new THREE.MeshStandardMaterial({
  color: 0xd4af37, // Altın sarısı
  roughness: 0.2,  // Yarı pürüzsüz
  metalness: 0.9   // Yüksek metalik etki
});
```

### Ortak Materyal Özellikleri

Tüm materyallerin miras aldığı temel özellikler şunlardır:

* **`transparent` & `opacity`:** Şeffaflığı açmak için mutlaka `transparent: true` yapılmalıdır:
  ```javascript
  material.transparent = true;
  material.opacity = 0.6;
  ```
* **`side`:** Yüzeyin hangi tarafının çizileceğini belirler (`THREE.FrontSide`, `THREE.BackSide` veya `THREE.DoubleSide`):
  ```javascript
  material.side = THREE.DoubleSide; // İç ve dış yüzeyi birlikte çizer
  ```

[⬆ İçindekiler'e dön](#icindekiler)

---

<a id="makale-3"></a>

## Makale 3: Kaplamalar ve Dokular (Textures)

> 📄 **Bu bölüm, Three.js dokümantasyonundaki şu makalenin çevirisidir:** [Textures](https://threejs.org/manual/#en/textures)  
> **Modül:** Visuals & Rendering (Kaplamalar)

Kaplamalar (Textures), 3D geometrilerin yüzeyine sarılan 2D bitmap görsellerdir (JPG, PNG). Bir nesneye yalnızca desen veya renk katmakla kalmaz; yüzey derinliği, yansıma haritaları ve pürüzlülük varyasyonları eklemek için de kullanılırlar.

<table>
  <tbody>
    <tr>
      <th scope="row">Ön koşullar:</th>
      <td>Görsel dosya formatları ve temel Three.js materyal yapıları.</td>
    </tr>
    <tr>
      <th scope="row">Öğrenme çıktıları:</th>
      <td>
        <ul>
          <li><code>TextureLoader</code> ile asenkron görsel yüklemek.</li>
          <li>Tekrarlama (wrap) ve ofset (offset) dönüşümlerini uygulamak.</li>
          <li>PBR doku haritaları (Normal, Roughness, Metalness) ile fotogerçekçi yüzeyler kurmak.</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

### Doku Yüklemek (TextureLoader)

Three.js'te doku yükleme işlemi tarayıcının asenkron mekanizmasıyla gerçekleşir:

```javascript
const loader = new THREE.TextureLoader();

const texture = loader.load(
  'textures/wall_color.jpg',
  function (texture) {
    console.log('Doku yüklendi!');
  },
  undefined,
  function (err) {
    console.error('Doku yükleme hatası:', err);
  }
);

const material = new THREE.MeshStandardMaterial({
  map: texture
});
```

### Tekrarlama ve Sarma Modları (Wrapping)

Bir dokuyu bir yüzeyde birden fazla kez tekrarlamak için dokunun sarma kuralı `THREE.RepeatWrapping` olarak ayarlanmalıdır:

```javascript
texture.wrapS = THREE.RepeatWrapping; // Yatayda tekrarla (U koordinatı)
texture.wrapT = THREE.RepeatWrapping; // Dikeyde tekrarla (V koordinatı)
texture.repeat.set(4, 4);             // 4x4 karo döşeme

// Dokuyu kaydırmak (offset) veya döndürmek (rotation):
texture.offset.set(0.5, 0.5);
texture.rotation = Math.PI / 4; // 45 derece döndür
```

### PBR Doku Haritaları Mimarisi

Fotogerçekçi bir modelde tek bir görsel yerine birden fazla harita aynı anda kullanılır:

```javascript
const advancedMaterial = new THREE.MeshStandardMaterial({
  map: loader.load('textures/wood_basecolor.jpg'),       // Renk haritası (Albedo)
  normalMap: loader.load('textures/wood_normal.jpg'),    // Derinlik/çentik yanılsaması
  roughnessMap: loader.load('textures/wood_roughness.jpg'), // Mat/parlak bölgeler
  metalnessMap: loader.load('textures/wood_metallic.jpg'),  // Metalik bölgeler
  aoMap: loader.load('textures/wood_ambient_occlusion.jpg') // Çatlak ve köşe gölgeleri
});
```

> [!NOTE]
> **Normal Map Neden Önemlidir?** Normal haritası, geometrinin çokgen (polygon) sayısını artırmadan RGB renk kanallarını $X, Y, Z$ yüzey normalleri olarak kullanarak ışığın kırılmasını değiştirir. Böylece düşük donanım gücüyle milyonlarca çokgenlik yüzey detayı elde edilir.

[⬆ İçindekiler'e dön](#icindekiler)

---

<a id="makale-4"></a>

## Makale 4: Işıklar ve Aydınlatma Türleri (Lights)

> 📄 **Bu bölüm, Three.js dokümantasyonundaki şu makalenin çevirisidir:** [Lights](https://threejs.org/manual/#en/lights)  
> **Modül:** Environment (Işıklandırma Türleri)

3D dünyada bir nesnenin hacmini ve derinliğini görebilmek ışıklandırmaya bağlıdır. Three.js fiziksel ışık kaynaklarını taklit eden zengin bir ışık koleksiyonuna sahiptir.

<table>
  <tbody>
    <tr>
      <th scope="row">Ön koşullar:</th>
      <td>3D Kartezyen koordinat sistemi ($X, Y, Z$) ve materyal bilgisi.</td>
    </tr>
    <tr>
      <th scope="row">Öğrenme çıktıları:</th>
      <td>
        <ul>
          <li>Farklı ışık türlerinin yayılma biçimlerini kavramak.</li>
          <li>Sahne ambiyansı ile noktasal ve yönsel aydınlatmaları harmanlamak.</li>
          <li>Dinamik gölge (shadow map) üretim adımlarını uygulamak.</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

### Işık Kaynakları Özeti

```
DirectionalLight:  │ │ │ │   (Güneş ışığı - paralel ışınlar)
AmbientLight:      ░ ░ ░ ░   (Yönsüz ortam aydınlatması)
PointLight:        * ---->   (Ampul - 360° küresel yayılım)
SpotLight:         \     /   (Projektör - koni biçimli yayılım)
                    \   /
```

### 1. AmbientLight (Ortam Işığı)

Sahnede yönü veya kaynağı olmayan, her nesneye eşit miktarda vuran ışıktır. Tek başına gölge oluşturmaz, yalnızca gölgelerin zifiri karanlık kalmasını önlemek için düşük şiddetle kullanılır:

```javascript
const ambientLight = new THREE.AmbientLight(0xffffff, 0.2);
scene.add(ambientLight);
```

### 2. HemisphereLight (Yarımküre Işığı)

Doğal açık hava ışığını simüle eder. Gökyüzünden gelen renk ile zeminden yansıyan rengi harmanlar:

```javascript
// Gökyüzü rengi, zemin rengi, şiddet
const hemiLight = new THREE.HemisphereLight(0xb1e1ff, 0xb97a20, 0.6);
scene.add(hemiLight);
```

### 3. DirectionalLight (Yönsel / Paralel Işık)

Güneş gibi sonsuz uzaklıktaki kaynaklardan gelen birbirine paralel ışınları temsil eder:

```javascript
const dirLight = new THREE.DirectionalLight(0xffffff, 1.2);
dirLight.position.set(10, 20, 10);
dirLight.target.position.set(0, 0, 0); // Işığın yöneldiği nokta
scene.add(dirLight);
scene.add(dirLight.target);
```

### 4. PointLight (Noktasal Işık)

Odanın ortasındaki bir ampul veya ateş gibi belirli bir noktadan her yöne yayılan ışıktır:

```javascript
// Renk, şiddet, maksimum etki mesafesi, zayıflama katsayısı
const pointLight = new THREE.PointLight(0xff9900, 2, 50, 2);
pointLight.position.set(0, 5, 0);
scene.add(pointLight);
```

### 5. SpotLight (Spot Işığı)

Tek bir noktadan belirli bir koni açısıyla yayılan sahne projektörüdür:

```javascript
const spotLight = new THREE.SpotLight(0xffffff, 2);
spotLight.position.set(0, 15, 0);
spotLight.angle = Math.PI / 6; // Koni genişliği (30 derece)
spotLight.penumbra = 0.5;      // Kenar yumuşaklığı (0 ile 1 arası)
scene.add(spotLight);
```

### Gölgeleri Açmak (Shadow Mapping)

Gölgeler işlemci maliyeti yüksek olduğu için varsayılan olarak kapalıdır. Gölgeleri etkinleştirmek 3 adımdan oluşur:

1. **Renderer üzerinde gölge haritasını açın:**
   ```javascript
   renderer.shadowMap.enabled = true;
   renderer.shadowMap.type = THREE.PCFSoftShadowMap; // Yumuşak kenarlı gölge
   ```
2. **Işığın gölge üretmesini sağlayın:**
   ```javascript
   dirLight.castShadow = true;
   dirLight.shadow.mapSize.width = 2048; // Gölge çözünürlüğü
   dirLight.shadow.mapSize.height = 2048;
   ```
3. **Nesnelerin gölge düşürme/alma ayarlarını yapın:**
   ```javascript
   mesh.castShadow = true;      // Geometri gölge üretir
   ground.receiveShadow = true; // Zemin gölgeyi kabul eder
   ```

[⬆ İçindekiler'e dön](#icindekiler)

---

<a id="makale-5"></a>

## Makale 5: Kameralar ve Kontroller (Cameras)

> 📄 **Bu bölüm, Three.js dokümantasyonundaki şu makalenin çevirisidir:** [Cameras](https://threejs.org/manual/#en/cameras)  
> **Modül:** Environment (Kamera Açıları ve Kontrolleri)

Kamera, sahnenin hangi açıdan, ne kadarlık bir derinlik hissiyle veya hangi projeksiyon kuralıyla render edileceğini yönetir.

<table>
  <tbody>
    <tr>
      <th scope="row">Ön koşullar:</th>
      <td>Temel trigonometri ve görüntüleme hacmi (frustum) kavramları.</td>
    </tr>
    <tr>
      <th scope="row">Öğrenme çıktıları:</th>
      <td>
        <ul>
          <li>Perspektif ve ortografik projeksiyon farkını anlamak.</li>
          <li>Frustum parametrelerini (fov, near, far) hatasız ayarlamak.</li>
          <li>OrbitControls ile etkileşimli kamera deneyimi kurmak.</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

### PerspectiveCamera (Perspektif Kamera)

İnsan gözünün çalışma mantığını taklit eder. Yakındaki cisimler büyük, uzaktaki cisimler küçük görünür:

```javascript
const fov = 60; // Dikey görüş alanı (Field of View - derece cinsinden)
const aspect = window.innerWidth / window.innerHeight; // En-boy oranı
const near = 0.1; // Ön kesme düzlemi
const far = 1000; // Arka kesme düzlemi

const camera = new THREE.PerspectiveCamera(fov, aspect, near, far);
camera.position.set(0, 5, 10);
camera.lookAt(0, 0, 0); // Kamerayı merkeze odakla
```

```
       /| ---------------- Far (Uzak düzlem)
      / |
     /  |
Kamera  | ---------------- Near (Yakın düzlem)
  *     |
     \  |
      \ |
       \|
```

> [!WARNING]
> **Z-Fighting Tehlikesi:** `near` değerini gereğinden küçük (örn: `0.00001`), `far` değerini ise çok büyük (örn: `1000000`) yapmayın. Derinlik arabelleği (Z-Buffer) bu hassasiyeti koruyamaz ve üst üste binen yüzeylerde rahatsız edici siyah titremeler meydana gelir.

### OrthographicCamera (Ortografik / İzometrik Kamera)

Perspektif küçülmeyi yok sayar. Bir nesne kameraya ne kadar uzak olursa olsun ekranda aynı boyutta çizilir. 2D oyunlar, CAD yazılımları veya izometrik şehir kurma simülasyonları için kullanılır:

```javascript
const left = -5;
const right = 5;
const top = 5;
const bottom = -5;
const near = 0.1;
const far = 50;

const orthoCamera = new THREE.OrthographicCamera(left, right, top, bottom, near, far);
```

### OrbitControls ile Fare Etkileşimi

Kullanıcının 3D sahneyi fareyle döndürmesi, kaydırması ve yakınlaştırması için en yaygın kontrol sınıfı `OrbitControls`'tür:

```javascript
import { OrbitControls } from 'three/addons/controls/OrbitControls.js';

const controls = new OrbitControls(camera, renderer.domElement);

// Yumuşak sürüklenme etkisi (damping)
controls.enableDamping = true;
controls.dampingFactor = 0.05;

// Hareket sınırlandırmaları
controls.minDistance = 2;   // En fazla ne kadar yaklaşabilir
controls.maxDistance = 50;  // En fazla ne kadar uzaklaşabilir
controls.maxPolarAngle = Math.PI / 2; // Zeminin altına inmeyi engelle
```

Kontrollerin fiziksel yumuşaklığını koruması için render döngüsünde güncellenmesi zorunludur:

```javascript
function animate() {
  controls.update(); // Damping için gereklidir
  renderer.render(scene, camera);
  requestAnimationFrame(animate);
}
requestAnimationFrame(animate);
```

[⬆ İçindekiler'e dön](#icindekiler)