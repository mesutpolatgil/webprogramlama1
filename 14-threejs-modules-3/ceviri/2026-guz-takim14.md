> **Uyarı:** Bu içerik, SCÜ Şarkışla UBYO Web Programlama I dersi kapsamında tamamen eğitim amaçlı çevrilmiş ve derlenmiştir. Orijinal dokümantasyon kaynakları (MDN Web Docs, Vue.js, Three.js vb.) kendi orijinal lisanslarına (CC-BY-SA, MIT) tabidir. Bu çalışmanın hiçbir ticari amacı yoktur.

## İçindekiler

- [3D Modelleri Yükleme](#3d-modelleri-yükleme)
  - [Başlamadan önce](#başlamadan-önce)
  - [Önerilen iş akışı](#önerilen-iş-akışı)
  - [Yükleme](#yükleme)
  - [Sorun Giderme](#sorun-giderme)
  - [Yardım İsteme](#yardım-isteme)
- [Arka Planlar ve Gökyüzü Kutuları (Backgrounds and Skyboxes)](#arka-planlar-ve-gökyüzü-kutuları-backgrounds-and-skyboxes)
  - [Arka Plan Görselinin En-Boy Oranını Koruma](#arka-plan-görselinin-en-boy-oranını-koruma)
  - [Gökyüzü Kutusu (Skybox) ve Küp Haritası (Cubemap)](#gökyüzü-kutusu-skybox-ve-küp-haritası-cubemap)
  - [Eşdikdörtgensel Harita (Equirectangular Map)](#eşdikdörtgensel-harita-equirectangular-map)
- [Son İşleme (Post Processing)](#son-işleme-post-processing)
  - [EffectComposer ve Pass Yapısı](#effectcomposer-ve-pass-yapısı)
  - [Temel Son İşleme Örneği (BloomPass ve FilmPass)](#temel-son-işleme-örneği-bloompass-ve-filmpass)
  - [Çalışma Zamanında Efekt Parametrelerini Değiştirme (GUI)](#çalışma-zamanında-efekt-parametrelerini-değiştirme-gui)
  - [Özel GLSL Gölgelendirici Oluşturma (ShaderPass)](#özel-glsl-gölgelendirici-oluşturma-shaderpass)
- [Nesne Seçme (Picking)](#nesne-seçme-picking)
  - [CPU Tabanlı Işın Gönderimi (Raycasting)](#cpu-tabanlı-ışın-gönderimi-raycasting)
  - [Raycasting Yönteminin Sınırlamaları](#raycasting-yönteminin-sınırlamaları)
  - [GPU Tabanlı Nesne Seçme (GPU Picking)](#gpu-tabanlı-nesne-seçme-gpu-picking)
- [Özet](#özet)

---

# 3D Modelleri Yükleme

3D modeller; her biri farklı amaçlara, çeşitli özelliklere ve değişen karmaşıklık seviyelerine sahip yüzlerce dosya formatında bulunur. `three.js` birçok yükleyici (loader) sağlasa da doğru formatı ve iş akışını seçmek, ileride zamandan tasarruf etmenizi ve hayal kırıklığı yaşamanızı önler. Bazı formatlarla çalışmak zordur, gerçek zamanlı deneyimler için verimsizdir veya şu an için tam olarak desteklenmemektedir.

Bu rehber, çoğu kullanıcı için önerilen bir iş akışını ve işler beklendiği gibi gitmediğinde deneyebileceğiniz önerileri sunar.

## Başlamadan önce

Yerel bir sunucu (local server) çalıştırma konusunda yeniyseniz, öncelikle **Kurulum (Installation)** bölümüyle başlayın. 3D modelleri görüntülerken karşılaşılan birçok yaygın hata, dosyaların doğru şekilde barındırılmasıyla (hosting) önlenebilir.

## Önerilen iş akışı

Mümkün olan her durumda **glTF** (GL Transmission Format) kullanmanızı öneririz. Formatın hem `.GLB` hem de `.GLTF` sürümleri iyi bir şekilde desteklenmektedir. glTF, çalışma zamanında (runtime) varlık iletimine odaklandığı için aktarımı kompakt ve yüklenmesi hızlıdır. Desteklediği özellikler arasında mesh'ler (ağlar), materyaller, dokular (textures), dış görünümler (skins), iskeletler, şekil hedefleri (morph targets), animasyonlar, ışıklar ve kameralar bulunur.

Kamuya açık glTF dosyaları Sketchfab gibi sitelerde bulunabilir veya çeşitli araçlar glTF dışa aktarma (export) desteği sunar:

- Blender Foundation tarafından geliştirilen **Blender**
- Allegorithmic tarafından geliştirilen **Substance Painter**
- Foundry tarafından geliştirilen **Modo**
- Marmoset tarafından geliştirilen **Toolbag**
- SideFX tarafından geliştirilen **Houdini**
- MAXON tarafından geliştirilen **Cinema 4D**
- Khronos Group tarafından geliştirilen **COLLADA2GLTF**
- Facebook tarafından geliştirilen **FBX2GLTF**
- Analytical Graphics Inc tarafından geliştirilen **OBJ2GLTF**
- …ve daha fazlası

Tercih ettiğiniz araçlar glTF'i desteklemiyorsa, geliştiricilerden glTF dışa aktarma desteği talep etmeyi veya glTF yol haritası (roadmap) başlığına yazmayı düşünebilirsiniz.

glTF bir seçenek olmadığında, **FBX**, **OBJ** veya **COLLADA** gibi popüler formatlar da mevcuttur ve düzenli olarak bakımı yapılmaktadır.

## Yükleme

`three.js` ile varsayılan olarak yalnızca birkaç yükleyici (ör. `ObjectLoader`) dahil edilmiştir — diğerleri uygulamanıza ayrı ayrı eklenmelidir.

```javascript
import { GLTFLoader } from 'three/addons/loaders/GLTFLoader.js';
```

Bir yükleyiciyi içe aktardıktan (`import`) sonra, sahnenize bir model eklemeye hazırsınız. Söz dizimi (syntax) farklı yükleyiciler arasında değişiklik gösterir — başka bir format kullanırken o yükleyicinin örneklerini ve dokümantasyonunu kontrol edin. glTF için global script'lerle kullanım şu şekildedir:

```javascript
const loader = new GLTFLoader();

loader.load( 'path/to/model.glb', function ( gltf ) {

  scene.add( gltf.scene );

}, undefined, function ( error ) {

  console.error( error );

} );
```

## Sorun Giderme

Saatlerinizi harcayarak sanatsal bir şaheser modellediniz, web sayfasına yüklediniz ve — o da ne! 😭 Model bozulmuş, renkleri yanlış veya hiç görünmüyor. Şu sorun giderme adımlarıyla başlayın:

1. Hatalar için JavaScript konsolunu kontrol edin ve sonucu günlüğe kaydetmek (log) için `.load()` çağrısını yaparken bir `onError` geri çağırma fonksiyonu (callback) kullandığınızdan emin olun.
2. Modeli başka bir uygulamada görüntüleyin. glTF için `three.js` ve `babylon.js` tabanlı sürükle-bırak görüntüleyiciler mevcuttur. Model bir veya daha fazla uygulamada doğru görünüyorsa, `three.js` için bir hata bildirimi (bug report) oluşturun. Model hiçbir uygulamada görüntülenemiyorsa, modeli oluşturmak için kullandığınız uygulamaya hata bildirimi yapmanızı şiddetle öneririz.
3. Modeli `1000` kat büyütmeyi veya küçültmeyi deneyin. Birçok model farklı ölçeklerde oluşturulur ve kamera modelin içinde kalırsa büyük modeller görünmeyebilir.
4. Bir ışık kaynağı eklemeyi ve konumlandırmayı deneyin. Model karanlıkta kalmış olabilir.
5. Ağ (Network) sekmesinde `"C:\\Path\To\Model\texture.jpg"` gibi başarısız doku (texture) istekleri olup olmadığına bakın. Bunun yerine `images/texture.jpg` gibi modelinize göre göreceli (relative) yollar kullanın — bu işlem model dosyasını bir metin düzenleyicide düzenlemenizi gerektirebilir.

## Yardım İsteme

Yukarıdaki sorun giderme sürecini uyguladınız ve modeliniz hâlâ çalışmıyorsa, doğru şekilde yardım istemek çözüme daha hızlı ulaşmanızı sağlar. `three.js` forumunda bir soru paylaşın ve mümkünse modelinizi (veya aynı soruna sahip daha basit bir modeli) elinizdeki tüm formatlarda ekleyin. Başkasının sorunu hızlıca yeniden üretebilmesi için yeterli bilgiyi — ideal olarak canlı bir demoyu — mutlaka paylaşın.

---

# Arka Planlar ve Gökyüzü Kutuları (Backgrounds and Skyboxes)

Buradaki makalelerin çoğu arka plan için düz bir renk kullanır.

Statik bir arka plan eklemek, biraz CSS ayarlamak kadar basit olabilir. `THREE.js`'i duyarlı (responsive) hâle getirme makalesinden bir örnek alarak yalnızca 2 şeyi değiştirmemiz gerekir.

`canvas` elemanımızın arka planını bir görsele ayarlamak için biraz CSS eklememiz gerekir:

```html
<style>
body {
    margin: 0;
}
#c {
    width: 100%;
    height: 100%;
    display: block;
    background: url(resources/images/daikanyama.jpg) no-repeat center center;
    background-size: cover;
}
</style>
```

ve hiçbir şey çizmediğimiz yerlerin şeffaf olması için `WebGLRenderer`'a alfa (alpha) kullanmasını söylememiz gerekir:

```javascript
function main() {
  const canvas = document.querySelector('#c');
  const renderer = new THREE.WebGLRenderer({antialias: true, canvas});
  const renderer = new THREE.WebGLRenderer({
    antialias: true,
    canvas,
    alpha: true,
  });
```

Ve bir arka plan elde etmiş oluruz.

Eğer arka planın son işleme (post processing) efektlerinden etkilenmesini istiyorsak, arka planı `THREE.js` kullanarak çizmemiz gerekir.

`THREE.js` bunu oldukça basitleştirir. Sahnenin arka planını (`background`) doğrudan bir dokuya (texture) ayarlayabiliriz.


## Arka Plan Görselinin En-Boy Oranını Koruma

Bu sorunu, görselin yalnızca bir kısmını göstermek üzere dokunun `repeat` ve `offset` özelliklerini ayarlayarak çözebiliriz:

```javascript
function render(time) {

  ...

  // Görselin en-boy oranını doğru korumak için arka plan dokusunun
  // repeat ve offset özelliklerini ayarlayın.
  // Not: Görsel henüz yüklenmemiş olabilir.
  const canvasAspect = canvas.clientWidth / canvas.clientHeight;
  const imageAspect = bgTexture.image ? bgTexture.image.width / bgTexture.image.height : 1;
  const aspect = imageAspect / canvasAspect;

  bgTexture.offset.x = aspect > 1 ? (1 - 1 / aspect) / 2 : 0;
  bgTexture.repeat.x = aspect > 1 ? 1 / aspect : 1;

  bgTexture.offset.y = aspect > 1 ? 0 : (1 - aspect) / 2;
  bgTexture.repeat.y = aspect > 1 ? 1 : aspect;

  ...

  renderer.render(scene, camera);

  requestAnimationFrame(render);
}
```

Ve artık arka planı `THREE.js` çiziyor. Üstteki CSS sürümüyle arasında görünür bir fark yok, ancak artık bir son işleme (post-processing) efekti kullanırsak arka plan da bundan etkilenecektir.

## Gökyüzü Kutusu (Skybox) ve Küp Haritası (Cubemap)

Elbette 3D bir sahnede genellikle istediğimiz şey statik bir arka plan değildir. Bunun yerine genellikle bir tür gökyüzü kutusu (skybox) isteriz. Gökyüzü kutusu tam olarak budur; üzerine gökyüzü çizilmiş bir kutu. Kamerayı kutunun içine yerleştiririz ve arka planda bir gökyüzü varmış gibi görünür.

Bir gökyüzü kutusu oluşturmanın en yaygın yolu bir küp yapmak, ona bir doku (texture) uygulamak ve onu içeriden çizmektir. Küpün her bir yüzüne ufuk görüntüsüne benzeyen bir doku (doku koordinatlarını kullanarak) yerleştirirsiniz. Üzerine doku çizilmiş bir gökyüzü küresi (sky sphere) veya gökyüzü kubbesi (sky dome) kullanmak da oldukça yaygındır. Bunu muhtemelen kendi başınıza da çözebilirsiniz. Sadece bir küp veya küre oluşturun, bir doku uygulayın, dış yüzeyi yerine iç yüzeyini render etmemiz için `THREE.BackSide` olarak işaretleyin ve ya doğrudan sahnenize (veya yukarıdaki gibi) ekleyin ya da 2 sahne oluşturun: biri gökyüzü kutusunu/küresini/kubbesini çizmek için özel bir sahne, diğeri ise geri kalan her şeyi çizmek için normal bir sahne. Çizim yapmak için normal `PerspectiveCamera` kullanırsınız. `OrthographicCamera` kullanmanıza gerek yoktur.

Bir diğer çözüm ise Küp Haritası (Cubemap) kullanmaktır. Küp Haritası, bir küpün yüzeyleri olan 6 tarafa sahip özel bir doku türüdür. Standart doku koordinatlarını kullanmak yerine, rengi nereden alacağına karar vermek için merkezden dışarıya doğru bakan bir yön vektörü kullanır.

İşte Kaliforniya, Mountain View'daki Bilgisayar Tarihi Müzesi'ne (Computer History Museum) ait bir küp haritasının 6 görseli:

Bunları kullanmak için `CubeTextureLoader` ile yükleme yapar ve ardından bunu sahnenin arka planı (`background`) olarak ayarlarız:

```javascript
{
  const loader = new THREE.CubeTextureLoader();
  const texture = loader.load([
    'resources/images/cubemaps/computer-history-museum/pos-x.jpg',
    'resources/images/cubemaps/computer-history-museum/neg-x.jpg',
    'resources/images/cubemaps/computer-history-museum/pos-y.jpg',
    'resources/images/cubemaps/computer-history-museum/neg-y.jpg',
    'resources/images/cubemaps/computer-history-museum/pos-z.jpg',
    'resources/images/cubemaps/computer-history-museum/neg-z.jpg',
  ]);
  scene.background = texture;
}
```

Render (çizim) aşamasında dokuyu yukarıda yaptığımız gibi ayarlamamıza gerek yoktur:

```javascript
function render(time) {

  ...

  // Görselin en-boy oranını doğru korumak için arka plan dokusunun
  // repeat ve offset özelliklerini ayarlayın.
  // Not: Görsel henüz yüklenmemiş olabilir.
  const canvasAspect = canvas.clientWidth / canvas.clientHeight;
  const imageAspect = bgTexture.image ? bgTexture.image.width / bgTexture.image.height : 1;
  const aspect = imageAspect / canvasAspect;

  bgTexture.offset.x = aspect > 1 ? (1 - 1 / aspect) / 2 : 0;
  bgTexture.repeat.x = aspect > 1 ? 1 / aspect : 1;

  bgTexture.offset.y = aspect > 1 ? 0 : (1 - aspect) / 2;
  bgTexture.repeat.y = aspect > 1 ? 1 : aspect;

  ...

  renderer.render(scene, camera);

  requestAnimationFrame(render);
}
```

Kamerayı döndürebilmemiz için bazı kontroller ekleyelim:

```javascript
import {OrbitControls} from 'three/addons/controls/OrbitControls.js';

const fov = 75;
const aspect = 2;  // canvas varsayılanı
const near = 0.1;
const far = 5;
const far = 100;
const camera = new THREE.PerspectiveCamera(fov, aspect, near, far);
camera.position.z = 2;
camera.position.z = 3;

const controls = new OrbitControls(camera, canvas);
controls.target.set(0, 0, 0);
controls.update();
```

ve deneyelim. Kamerayı döndürmek ve küp haritasının (cubemap) etrafımızı sardığını görmek için örneğin üzerine tıklayıp sürükleyin.

## Eşdikdörtgensel Harita (Equirectangular Map)

Bir diğer seçenek ise Eşdikdörtgensel (Equirectangular) harita kullanmaktır. Bu, 360 derecelik bir kameranın çektiği türden bir fotoğraftır.

İşte bu siteden bulduğum bir örnek:

```javascript
{
  const loader = new THREE.CubeTextureLoader();
  const texture = loader.load([
    'resources/images/cubemaps/computer-history-museum/pos-x.jpg',
    'resources/images/cubemaps/computer-history-museum/neg-x.jpg',
    'resources/images/cubemaps/computer-history-museum/pos-y.jpg',
    'resources/images/cubemaps/computer-history-museum/neg-y.jpg',
    'resources/images/cubemaps/computer-history-museum/pos-z.jpg',
    'resources/images/cubemaps/computer-history-museum/neg-z.jpg',
  ]);
  scene.background = texture;
  const loader = new THREE.TextureLoader();
  const texture = loader.load(
    'resources/images/equirectangularmaps/tears_of_steel_bridge_2k.jpg',
    () => {
      texture.mapping = THREE.EquirectangularReflectionMapping;
      texture.colorSpace = THREE.SRGBColorSpace;
      scene.background = texture;
    });
}
```

Ve hepsi bu kadar.

Bunu yükleme (load) sırasında yapmak yerine, eşdikdörtgensel (equirectangular) bir görseli önceden bir küp haritasına (cubemap) da dönüştürebilirsiniz. İşte bunu sizin yerinize yapacak bir site:

---

# Son İşleme (Post Processing)

Son işleme (post processing), genel olarak 2D bir görüntüye bir tür efekt veya filtre uygulanması anlamına gelir. `THREE.js` söz konusu olduğunda, içinde bir sürü mesh (ağ) bulunan bir sahnemiz vardır. Bu sahneyi 2D bir görüntüye render ederiz (çizeriz). Normalde bu görüntü doğrudan `canvas` içine render edilir ve tarayıcıda görüntülenir; ancak bunun yerine görüntüyü bir render hedefine (render target) aktarabilir ve `canvas` üzerine çizmeden önce sonuca bazı son işleme efektleri uygulayabiliriz. Ana sahne işlemesinden sonra (post) gerçekleştiği için buna son işleme adı verilir.

Instagram benzeri filtreler, Photoshop filtreleri vb. son işlemeye örnek olarak verilebilir.

## EffectComposer ve Pass Yapısı

`THREE.js`, bir son işleme hattı (pipeline) kurmaya yardımcı olmak için bazı örnek sınıflara sahiptir. Çalışma mantığı şöyledir: bir `EffectComposer` oluşturursunuz ve buna birden fazla `Pass` (geçiş) nesnesi eklersiniz. Ardından `EffectComposer.render` metodunu çağırırsınız; bu da sahnenizi bir render hedefine çizer ve ardından her bir `Pass` adımını uygular.

Her bir `Pass`; vinyet (kenar karartma) ekleme, bulanıklaştırma (blur), parlama (bloom) uygulama, film greni ekleme, renk tonu (hue), doygunluk (saturation), kontrast ayarlama vb. gibi bir son işleme efekti olabilir ve en sonunda sonucu `canvas` üzerine render eder.

`EffectComposer` sınıfının nasıl çalıştığını anlamak biraz önemlidir. İki adet render hedefi oluşturur. Bunlara `rtA` ve `rtB` diyelim.

Ardından, her bir geçişi uygulamak istediğiniz sırayla eklemek için `EffectComposer.addPass` metodunu çağırırsınız. Geçişler (passes) daha sonra şuna benzer bir şekilde uygulanır:

İlk olarak `RenderPass` içine aktardığınız sahne `rtA`'ya render edilir, ardından `rtA` bir sonraki geçişe (pass) ne olursa olsun aktarılır. Bu geçiş `rtA`'yı girdi olarak kullanır, kendi işlemini yapar ve sonuçları `rtB`'ye yazar. Daha sonra `rtB` bir sonraki geçişe aktarılır; bu geçiş de `rtB`'yi girdi olarak kullanıp tekrar `rtA`'ya yazar. Bu süreç tüm geçişler boyunca bu şekilde devam eder.

Her bir `Pass` nesnesinin 4 temel seçeneği vardır:

- **`enabled`**
  Bu geçişin kullanılıp kullanılmayacağını belirler.
- **`needsSwap`**
  Bu geçiş tamamlandıktan sonra `rtA` ve `rtB`'nin yer değiştirip değiştirmeyeceğini (swap) belirler.
- **`clear`**
  Bu geçiş render edilmeden önce ekranın/hedefin temizlenip temizlenmeyeceğini belirler.
- **`renderToScreen`**
  Mevcut hedef render hedefi yerine doğrudan `canvas` üzerine render edilip edilmeyeceğini belirler. Çoğu kullanım senaryosunda geçiş zincirindeki son geçiş otomatik olarak ekrana render edildiği için bu bayrağı açıkça ayarlamanıza gerek yoktur.

## Temel Son İşleme Örneği (BloomPass ve FilmPass)

Şimdi temel bir örnek oluşturalım. Duyarlılık (responsiveness) makalesindeki örnekle başlayacağız.

Bunun için öncelikle bir `EffectComposer` oluşturuyoruz:

```javascript
const composer = new EffectComposer(renderer);
```

Ardından ilk geçiş olarak, sahnemizi kameramızla birlikte ilk render hedefine çizecek olan bir `RenderPass` ekliyoruz:

```javascript
composer.addPass(new RenderPass(scene, camera));
```

Sonrasında bir `BloomPass` ekliyoruz. `BloomPass`, girdisini genellikle daha küçük bir render hedefine çizer ve sonucu bulanıklaştırır. Ardından bu bulanıklaştırılmış sonucu orijinal girdinin üzerine ekler. Bu da sahnenin parlamasını (bloom) sağlar:

```javascript
const bloomPass = new BloomPass(
    1,    // güç (strength)
    25,   // çekirdek boyutu (kernel size)
    4,    // sigma ?
    256,  // bulanıklaştırma render hedefi çözünürlüğü
);
composer.addPass(bloomPass);
```

Sonrasında girdisinin üzerine gürültü (noise) ve tarama çizgileri (scanlines) çizen bir `FilmPass` ekledik:

```javascript
const filmPass = new FilmPass(
    0.5,    // yoğunluk (intensity)
    false,  // gri tonlama (grayscale)
);
composer.addPass(filmPass);
```

Son olarak, sRGB'ye renk uzayı dönüşümü ve isteğe bağlı ton eşleme (tone mapping) gerçekleştiren bir `OutputPass` ekledik. Bu geçiş genellikle geçiş zincirinin son adımıdır:

```javascript
const outputPass = new OutputPass();
composer.addPass(outputPass);
```

Bu sınıfları kullanabilmek için birkaç betiği (script) içe aktarmamız (import) gerekir:

```javascript
import {EffectComposer} from 'three/addons/postprocessing/EffectComposer.js';
import {RenderPass} from 'three/addons/postprocessing/RenderPass.js';
import {BloomPass} from 'three/addons/postprocessing/BloomPass.js';
import {FilmPass} from 'three/addons/postprocessing/FilmPass.js';
import {OutputPass} from 'three/addons/postprocessing/OutputPass.js';
```

Hemen hemen her türlü son işleme (post processing) için `EffectComposer.js`, `RenderPass.js` ve `OutputPass.js` gereklidir.

Yapmamız gereken son şeyler; `WebGLRenderer.render` yerine `EffectComposer.render` kullanmak ve `EffectComposer`'a `canvas` boyutuyla eşleşmesini söylemektir:

```javascript
function render(now) {
  time *= 0.001;
let then = 0;
function render(now) {
  now *= 0.001;  // saniyeye çevir
  const deltaTime = now - then;
  then = now;

  if (resizeRendererToDisplaySize(renderer)) {
    const canvas = renderer.domElement;
    camera.aspect = canvas.clientWidth / canvas.clientHeight;
    camera.updateProjectionMatrix();
    composer.setSize(canvas.width, canvas.height);
  }

  cubes.forEach((cube, ndx) => {
    const speed = 1 + ndx * .1;
    const rot = time * speed;
    const rot = now * speed;
    cube.rotation.x = rot;
    cube.rotation.y = rot;
  });

  renderer.render(scene, camera);
  composer.render(deltaTime);

  requestAnimationFrame(render);
}
```

`EffectComposer.render`, son karenin (frame) render edilmesinden bu yana geçen süreyi saniye cinsinden ifade eden bir `deltaTime` parametresi alır. Efektlerden herhangi birinin animasyonlu olması ihtimaline karşı bu değeri çeşitli efektlere iletir. Bu örnekte `FilmPass` animasyonludur.

## Çalışma Zamanında Efekt Parametrelerini Değiştirme (GUI)

Çalışma zamanında (runtime) efekt parametrelerini değiştirmek genellikle `uniform` değerlerini ayarlamayı gerektirir. Parametrelerden bazılarını ayarlamak için bir GUI (grafik kullanıcı arayüzü) ekleyelim. Hangi değerleri kolayca ayarlayabileceğinizi ve bunları nasıl değiştireceğinizi bulmak, ilgili efektin kodunu kurcalamayı gerektirir.

`BloomPass.js` dosyasının içine baktığımda şu satırı buldum:

```javascript
this.combineUniforms[ 'strength' ].value = strength;
```

Dolayısıyla `strength` (güç) değerini şu şekilde ayarlayabiliriz:

```javascript
bloomPass.combineUniforms.strength.value = someValue;
```

Benzer şekilde `FilmPass.js` dosyasına baktığımda şu satırları buldum:

```javascript
this.uniforms.intensity.value = intensity;
this.uniforms.grayscale.value = grayscale;
```

Bu da bunların nasıl ayarlanacağını oldukça net bir şekilde gösteriyor.

Bu değerleri ayarlamak için hızlıca bir GUI oluşturalım:

```javascript
import {GUI} from 'three/addons/libs/lil-gui.module.min.js';
```

ve

```javascript
const gui = new GUI();
{
  const folder = gui.addFolder('BloomPass');
  folder.add(bloomPass.combineUniforms.strength, 'value', 0, 2).name('strength');
  folder.open();
}
{
  const folder = gui.addFolder('FilmPass');
  folder.add(filmPass.uniforms.grayscale, 'value').name('grayscale');
  folder.add(filmPass.uniforms.intensity, 'value', 0, 1).name('intensity');
  folder.open();
}
```

ve artık bu ayarları değiştirebiliriz:

## Özel GLSL Gölgelendirici Oluşturma (ShaderPass)

Bu, kendi efektimizi yapmaya yönelik küçük bir adımdı.

Son işleme (post processing) efektleri gölgelendiriciler (shaders) kullanır. Gölgelendiriciler, **GLSL** (Graphics Library Shading Language) adı verilen bir dille yazılır. Tüm dili baştan sona ele almak bu makaleler için fazlasıyla büyük bir konudur. Başlangıç yapmak için belki bu makaleye ve belki de *The Book of Shaders* kaynağına göz atabilirsiniz.

Yine de başlamanıza yardımcı olacak bir örneğin faydalı olacağını düşünüyorum; bu yüzden basit bir GLSL son işleme gölgelendiricisi yapalım. Görüntüyü bir renkle çarpmamızı sağlayan bir gölgelendirici oluşturacağız.

Son işleme için `THREE.js`, `ShaderPass` adında kullanışlı bir yardımcı sınıf sağlar. Bu sınıf; bir köşe gölgelendiricisi (vertex shader), bir parça gölgelendiricisi (fragment shader) ve varsayılan girdileri tanımlayan bilgileri içeren bir nesne alır. Önceki geçişin (pass) sonuçlarını almak için hangi dokudan (texture) okuma yapılacağını ve sonucun nereye (ya `EffectComposer`'ın render hedeflerinden birine ya da `canvas`'a) render edileceğini kendisi ayarlar.

Önceki geçişin sonucunu bir renkle çarpan basit bir son işleme gölgelendiricisi:

```javascript
const colorShader = {
  uniforms: {
    tDiffuse: { value: null },
    color:    { value: new THREE.Color(0x88CCFF) },
  },
  vertexShader: `
    varying vec2 vUv;
    void main() {
      vUv = uv;
      gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1);
    }
  `,
  fragmentShader: `
    varying vec2 vUv;
    uniform sampler2D tDiffuse;
    uniform vec3 color;
    void main() {
      vec4 previousPassColor = texture2D(tDiffuse, vUv);
      gl_FragColor = vec4(
          previousPassColor.rgb * color,
          previousPassColor.a);
    }
  `,
};
```

Yukarıdaki kodda `tDiffuse`, `ShaderPass`'in önceki geçişin sonuç dokusunu aktarmak için kullandığı isimdir; bu yüzden ona hemen her zaman ihtiyacımız vardır. Ardından `color` değişkenini bir `THREE.js` `Color` nesnesi olarak tanımlarız.

Sonrasında bir köşe gölgelendiricisine (`vertexShader`) ihtiyacımız var. Son işleme için burada gösterilen köşe gölgelendiricisi neredeyse standarttır ve nadiren değiştirilmesi gerekir. Çok fazla ayrıntıya girmeden (yukarıda bağlantısı verilen makalelere bakabilirsiniz) belirtmek gerekirse; `uv`, `projectionMatrix`, `modelViewMatrix` ve `position` değişkenlerinin tümü `THREE.js` tarafından otomatik olarak eklenir.

Son olarak bir parça gölgelendiricisi (`fragmentShader`) oluştururuz. İçinde, şu satırla önceki geçişten bir piksel rengi alırız:

```glsl
vec4 previousPassColor = texture2D(tDiffuse, vUv);
```

bunu kendi rengimizle çarpar ve sonucu `gl_FragColor` değişkenine atarız:

```glsl
gl_FragColor = vec4(
    previousPassColor.rgb * color,
    previousPassColor.a);
```

Rengin 3 değerini ayarlamak için basit bir GUI ekleyelim:

```javascript
const gui = new GUI();
gui.add(colorPass.uniforms.color.value, 'r', 0, 4).name('red');
gui.add(colorPass.uniforms.color.value, 'g', 0, 4).name('green');
gui.add(colorPass.uniforms.color.value, 'b', 0, 4).name('blue');
```

Bu bize görüntüyü bir renkle çarpan basit bir son işleme efekti verir:

Yukarıda da belirtildiği gibi, GLSL ve özel gölgelendiricilerin (custom shaders) nasıl yazılacağına dair tüm ayrıntılar bu makaleler için fazla kapsamlıdır. WebGL'in kendi başına nasıl çalıştığını gerçekten öğrenmek istiyorsanız bu makalelere göz atabilirsiniz. Bir diğer harika kaynak ise `THREE.js` deposundaki (repo) mevcut son işleme (post processing) gölgelendiricilerini incelemektir. Bazıları diğerlerinden daha karmaşıktır ancak daha küçük olanlarla başlarsanız nasıl çalıştıkları hakkında fikir edinebilirsiniz.

`THREE.js` deposundaki son işleme efektlerinin çoğu ne yazık ki belgelenmemiştir (undocumented); bu nedenle bunları kullanmak için örnekleri veya doğrudan efektlerin kendi kodlarını okumanız gerekecektir. Umarım bu basit örnekler ve render hedefleri (render targets) hakkındaki makale, başlangıç yapmanız için yeterli bağlamı sağlar.

---

# Nesne Seçme (Picking)

Nesne seçme (picking), kullanıcının hangi nesneye tıkladığını veya dokunduğunu belirleme sürecini ifade eder. Nesne seçmeyi uygulamanın her birinin kendine özgü artıları ve eksileri olan pek çok yolu vardır. En yaygın 2 yöntemi inceleyelim.

## CPU Tabanlı Işın Gönderimi (Raycasting)

Muhtemelen nesne seçmenin en yaygın yolu ışın gönderimi (raycasting) yapmaktır; bu da fareden sahnenin görüş piramidi (frustum) boyunca bir ışın göndermek ve bu ışının hangi nesnelerle kesiştiğini hesaplamak anlamına gelir. Kavramsal olarak oldukça basittir.

İlk olarak farenin konumunu alırız. Kameranın projeksiyonunu ve yönelimini uygulayarak bu konumu dünya uzayına (world space) dönüştürürüz. Kameranın görüş piramidinin yakın düzleminden (near plane) uzak düzlemine (far plane) doğru bir ışın hesaplarız. Ardından, sahnedeki her bir nesnenin her bir üçgeni için bu ışının o üçgenle kesişip kesişmediğini kontrol ederiz. Sahnenizde 1000 nesne varsa ve her nesne 1000 üçgenden oluşuyorsa, 1 milyon üçgenin kontrol edilmesi gerekecektir.

Yapılabilecek birkaç optimizasyon arasında, öncelikle ışının nesnenin sınırlayıcı küresi (bounding sphere) veya sınırlayıcı kutusu (bounding box) —yani tüm nesneyi içine alan küre veya kutu— ile kesişip kesişmediğini kontrol etmek yer alır. Işın bunlardan biriyle kesişmiyorsa, o nesnenin üçgenlerini kontrol etmemize gerek kalmaz.

`THREE.js`, tam olarak bu işi yapan bir `Raycaster` sınıfı sağlar.

100 nesneden oluşan bir sahne yapalım ve onları seçmeyi deneyelim. Duyarlı (responsive) sayfalar hakkındaki makaleden bir örnekle başlayacağız.

Birkaç değişiklik yapalım:

Kamerayı başka bir nesneye ebeveyn (parent) olarak bağlayacağız; böylece o nesneyi döndürdüğümüzde kamera tıpkı bir özçekim (selfie) çubuğu gibi sahnenin etrafında hareket edecek:

```javascript
const fov = 60;
const aspect = 2;  // canvas varsayılanı
const near = 0.1;
const far = 200;
const camera = new THREE.PerspectiveCamera(fov, aspect, near, far);
camera.position.z = 30;

const scene = new THREE.Scene();
scene.background = new THREE.Color('white');

// kamerayı bir direğe yerleştirin (bir nesneye bağlayın)
// böylece direği döndürerek kamerayı sahnenin etrafında hareket ettirebiliriz
const cameraPole = new THREE.Object3D();
scene.add(cameraPole);
cameraPole.add(camera);
```

ve `render` fonksiyonunda kamera direğini döndüreceğiz:

```javascript
cameraPole.rotation.y = time * .1;
```

Ayrıca ışığı kameraya bağlayalım ki ışık da onunla birlikte hareket etsin:

```javascript
scene.add(light);
camera.add(light);
```

Rastgele konumlarda, yönelimlerde ve ölçeklerde, rastgele renklere sahip 100 küp oluşturalım:

```javascript
const boxWidth = 1;
const boxHeight = 1;
const boxDepth = 1;
const geometry = new THREE.BoxGeometry(boxWidth, boxHeight, boxDepth);

function rand(min, max) {
  if (max === undefined) {
    max = min;
    min = 0;
  }
  return min + (max - min) * Math.random();
}

function randomColor() {
  return `hsl(${rand(360) | 0}, ${rand(50, 100) | 0}%, 50%)`;
}

const numObjects = 100;
for (let i = 0; i < numObjects; ++i) {
  const material = new THREE.MeshPhongMaterial({
    color: randomColor(),
  });

  const cube = new THREE.Mesh(geometry, material);
  scene.add(cube);

  cube.position.set(rand(-20, 20), rand(-20, 20), rand(-20, 20));
  cube.rotation.set(rand(Math.PI), rand(Math.PI), 0);
  cube.scale.set(rand(3, 6), rand(3, 6), rand(3, 6));
}
```

Ve son olarak nesne seçimi yapalım.

Seçim işlemini yönetmek için basit bir sınıf oluşturalım:

```javascript
class PickHelper {
  constructor() {
    this.raycaster = new THREE.Raycaster();
    this.pickedObject = null;
    this.pickedObjectSavedColor = 0;
  }
  pick(normalizedPosition, scene, camera, time) {
    // eğer seçilmiş bir nesne varsa rengini eski haline getir
    if (this.pickedObject) {
      this.pickedObject.material.emissive.setHex(this.pickedObjectSavedColor);
      this.pickedObject = undefined;
    }

    // görüş piramidi boyunca bir ışın gönder
    this.raycaster.setFromCamera(normalizedPosition, camera);
    // ışının kesiştiği nesnelerin listesini al
    const intersectedObjects = this.raycaster.intersectObjects(scene.children);
    if (intersectedObjects.length) {
      // ilk nesneyi seç. En yakın olan budur
      this.pickedObject = intersectedObjects[0].object;
      // rengini kaydet
      this.pickedObjectSavedColor = this.pickedObject.material.emissive.getHex();
      // yayma (emissive) rengini yanıp sönen kırmızı/sarı yap
      this.pickedObject.material.emissive.setHex((time * 8) % 2 > 1 ? 0xFFFF00 : 0xFF0000);
    }
  }
}
```

Gördüğünüz gibi bir `Raycaster` oluşturuyoruz ve ardından sahneye bir ışın göndermek için `pick` fonksiyonunu çağırabiliyoruz. Işın bir şeye çarparsa, çarptığı ilk nesnenin rengini değiştiriyoruz.

Elbette bu fonksiyonu yalnızca kullanıcı fare tuşuna bastığında çağırabilirdik (ki genellikle istediğiniz şey budur), ancak bu örnekte farenin altında ne varsa her karede (frame) seçeceğiz. Bunu yapmak için öncelikle farenin nerede olduğunu takip etmemiz gerekir:

```javascript
const pickPosition = {x: 0, y: 0};
clearPickPosition();

...

function getCanvasRelativePosition(event) {
  const rect = canvas.getBoundingClientRect();
  return {
    x: (event.clientX - rect.left) * canvas.width  / rect.width,
    y: (event.clientY - rect.top ) * canvas.height / rect.height,
  };
}

function setPickPosition(event) {
  const pos = getCanvasRelativePosition(event);
  pickPosition.x = (pos.x / canvas.width ) *  2 - 1;
  pickPosition.y = (pos.y / canvas.height) * -2 + 1;  // Y eksenini ters çevirdiğimize dikkat edin
}

function clearPickPosition() {
  // her zaman bir konumu olan farenin aksine,
  // kullanıcı ekrana dokunmayı bıraktığında seçimi
  // durdurmak isteriz. Şimdilik bir şeyi seçme
  // ihtimali düşük bir değer atıyoruz
  pickPosition.x = -100000;
  pickPosition.y = -100000;
}

window.addEventListener('mousemove', setPickPosition);
window.addEventListener('mouseout', clearPickPosition);
window.addEventListener('mouseleave', clearPickPosition);
```

Normalleştirilmiş (normalized) bir fare konumu kaydettiğimize dikkat edin. `canvas` boyutundan bağımsız olarak, solda `-1`'den sağda `+1`'e giden bir değere ihtiyacımız vardır. Benzer şekilde altta `-1`'den üstte `+1`'e giden bir değere ihtiyacımız vardır.

Hazır başlamışken mobil cihazları da destekleyelim:

```javascript
window.addEventListener('touchstart', (event) => {
  // pencerenin kaydırılmasını (scroll) engelle
  event.preventDefault();
  setPickPosition(event.touches[0]);
}, {passive: false});

window.addEventListener('touchmove', (event) => {
  setPickPosition(event.touches[0]);
});

window.addEventListener('touchend', clearPickPosition);
```

Ve son olarak `render` fonksiyonumuzda `PickHelper`'ın `pick` fonksiyonunu çağırıyoruz:

```javascript
const pickHelper = new PickHelper();

function render(time) {
  time *= 0.001;  // saniyeye çevir

  ...

  pickHelper.pick(pickPosition, scene, camera, time);

  renderer.render(scene, camera);

  ...
```

ve işte sonuç:

## Raycasting Yönteminin Sınırlamaları

Bu yöntem harika çalışıyor gibi görünüyor ve muhtemelen birçok kullanım senaryosu için de öyledir; ancak birkaç sorunu vardır:

1. CPU tabanlıdır.
2. JavaScript her bir nesnenin üzerinden geçer ve ışının o nesnenin sınırlayıcı kutusu (bounding box) veya sınırlayıcı küresi (bounding sphere) ile kesişip kesişmediğini kontrol eder. Eğer kesişiyorsa, JavaScript o nesnedeki her bir üçgenin üzerinden tek tek geçmeli ve ışının üçgenle kesişip kesişmediğini kontrol etmelidir.
3. Bunun iyi tarafı, JavaScript'in ışının üçgenle tam olarak nerede kesiştiğini kolayca hesaplayabilmesi ve bu veriyi bize sağlayabilmesidir. Örneğin, kesişimin gerçekleştiği yere bir işaretçi (marker) koymak isterseniz bu çok işe yarar.
4. Kötü tarafı ise bunun CPU için yapılacak çok fazla iş olmasıdır. Çok sayıda üçgene sahip nesneleriniz varsa bu işlem yavaşlayabilir.
5. Sıra dışı gölgelendiricileri (shaders) veya yer değiştirmeleri (displacements) hesaba katmaz.
6. Geometriyi deforme eden veya biçimini değiştiren (morph) bir gölgelendiriciniz varsa, JavaScript'in bu deformasyondan haberi olmaz ve bu nedenle yanlış sonuç verir. Örneğin bildiğim kadarıyla bu yöntemi iskeletli/giydirilmiş (skinned) nesnelerle kullanamazsınız.
7. Şeffaf delikleri hesaba katmaz.

Örnek olarak küplere şu dokuyu (texture) uygulayalım:

Sadece şu değişiklikleri yapacağız:

```javascript
const loader = new THREE.TextureLoader();
const texture = loader.load('resources/images/frame.png');

const numObjects = 100;
for (let i = 0; i < numObjects; ++i) {
  const material = new THREE.MeshPhongMaterial({
    color: randomColor(),
    map: texture,
    transparent: true,
    side: THREE.DoubleSide,
    alphaTest: 0.1,
  });

  const cube = new THREE.Mesh(geometry, material);
  scene.add(cube);

  ...
```

Ve bunu çalıştırdığınızda sorunu hemen fark edeceksiniz:

Bir kutunun içinden başka bir nesneyi seçmeyi deneyin; seçemezsiniz.

Bunun nedeni, JavaScript'in dokuların (textures) ve materyallerin içine kolayca bakıp nesnenizin bir kısmının gerçekten şeffaf olup olmadığını anlayamamasıdır.

## GPU Tabanlı Nesne Seçme (GPU Picking)

Tüm bu sorunların çözümü GPU tabanlı nesne seçme (GPU based picking) kullanmaktır. Ne yazık ki kavramsal olarak basit olsa da, kullanımı yukarıdaki ışın gönderimi (ray casting) yönteminden daha karmaşıktır.

GPU tabanlı nesne seçme yapmak için, her bir nesneyi ekran dışında (offscreen) benzersiz bir renkte render ederiz. Ardından fare konumuna karşılık gelen pikselin rengine bakarız. Bu renk bize hangi nesnenin seçildiğini söyler.

Bu yöntem yukarıdaki 2. ve 3. sorunları çözebilir. 1. soruna, yani hıza gelince, bu durum gerçekten koşullara bağlıdır. Her nesnenin iki kez çizilmesi gerekir: bir kez görüntülemek için, bir kez de seçme işlemi için. Daha gelişmiş çözümlerle belki bu ikisi aynı anda yapılabilir ancak biz burada bunu denemeyeceğiz.

Yapabileceğimiz bir şey şu ki; yalnızca tek bir pikseli okuyacağımız için kamerayı yalnızca o tek piksel çizilecek şekilde ayarlayabiliriz. Bunu, `THREE.js`'e daha büyük bir dikdörtgenin yalnızca daha küçük bir parçasını render eden bir kamera hesaplamasını söylememizi sağlayan `PerspectiveCamera.setViewOffset` metodunu kullanarak yapabiliriz. Bu bize biraz zaman kazandıracaktır.

Şu an için `THREE.js`'de bu tür bir seçim yapabilmek adına 2 sahne oluşturmamız gerekiyor. Birini normal mesh'lerimizle dolduracağız. Diğerini ise seçme (picking) materyalimizi kullanan mesh'lerle dolduracağız.

Öyleyse, önce ikinci bir sahne oluşturun ve arka planının siyaha temizlendiğinden emin olun:

```javascript
const scene = new THREE.Scene();
scene.background = new THREE.Color('white');
const pickingScene = new THREE.Scene();
pickingScene.background = new THREE.Color(0);
```

Ardından, ana sahneye yerleştirdiğimiz her küp için orijinal küple aynı konumda karşılık gelen bir "seçme küpü" (picking cube) oluşturur, bunu `pickingScene` içine koyar ve materyalini nesnenin kimliğini (id) renk olarak çizecek bir şeye ayarlarız. Ayrıca daha sonra bir kimliği aradığımızda onu karşılık gelen nesneyle eşleştirebilmek için kimliklerden nesnelere giden bir harita (map) tutarız:

```javascript
const idToObject = {};
const numObjects = 100;
for (let i = 0; i < numObjects; ++i) {
  const id = i + 1;
  const material = new THREE.MeshPhongMaterial({
    color: randomColor(),
    map: texture,
    transparent: true,
    side: THREE.DoubleSide,
    alphaTest: 0.1,
  });

  const cube = new THREE.Mesh(geometry, material);
  scene.add(cube);
  idToObject[id] = cube;

  cube.position.set(rand(-20, 20), rand(-20, 20), rand(-20, 20));
  cube.rotation.set(rand(Math.PI), rand(Math.PI), 0);
  cube.scale.set(rand(3, 6), rand(3, 6), rand(3, 6));

  const pickingMaterial = new THREE.MeshPhongMaterial({
    emissive: new THREE.Color().setHex(id, THREE.NoColorSpace),
    color: new THREE.Color(0, 0, 0),
    specular: new THREE.Color(0, 0, 0),
    map: texture,
    transparent: true,
    side: THREE.DoubleSide,
    alphaTest: 0.5,
    blending: THREE.NoBlending,
  });
  const pickingCube = new THREE.Mesh(geometry, pickingMaterial);
  pickingScene.add(pickingCube);
  pickingCube.position.copy(cube.position);
  pickingCube.rotation.copy(cube.rotation);
  pickingCube.scale.copy(cube.scale);
}
```

Burada `MeshPhongMaterial` sınıfını amacı dışında (bir hile olarak) kullandığımıza dikkat edin. `emissive` (yayma) rengini `id` değerimize, `color` ve `specular` değerlerini ise `0`'a ayarlayarak, yalnızca dokunun alfa (alpha) değerinin `alphaTest` değerinden büyük olduğu yerlerde `id` değerinin render edilmesini sağlamış oluruz. Ayrıca `id` değerinin alfa ile çarpılmaması için `blending` özelliğini `NoBlending` olarak ayarlamamız gerekir.

`MeshPhongMaterial`'i bu şekilde kullanmanın en iyi çözüm olmayabileceğini unutmayın; çünkü bu hesaplamalara ihtiyacımız olmasa bile seçme sahnesini çizerken tüm ışıklarımızı hesaplamaya devam edecektir. Daha optimize bir çözüm, yalnızca dokunun alfa değerinin `alphaTest`'ten büyük olduğu yerlere `id` değerini yazan özel bir gölgelendirici (custom shader) oluşturmak olacaktır.

Işın gönderimi (ray casting) yerine piksellerden seçim yaptığımız için, seçim konumunu ayarlayan kodu yalnızca pikselleri kullanacak şekilde değiştirebiliriz:

```javascript
function setPickPosition(event) {
  const pos = getCanvasRelativePosition(event);
  pickPosition.x = (pos.x / canvas.clientWidth ) *  2 - 1;
  pickPosition.y = (pos.y / canvas.clientHeight) * -2 + 1;  // Y eksenini ters çevirdiğimize dikkat edin
  pickPosition.x = pos.x;
  pickPosition.y = pos.y;
}
```

Şimdi `PickHelper` sınıfını `GPUPickHelper` olarak değiştirelim. Render hedefleri (render targets) makalesinde ele aldığımız gibi bir `WebGLRenderTarget` kullanacaktır. Buradaki render hedefimiz yalnızca tek bir piksel boyutundadır (`1x1`):

```javascript
class PickHelper {
class GPUPickHelper {
  constructor() {
    this.raycaster = new THREE.Raycaster();
    // 1x1 piksellik bir render hedefi oluştur
    this.pickingTexture = new THREE.WebGLRenderTarget(1, 1);
    this.pixelBuffer = new Uint8Array(4);
    this.pickedObject = null;
    this.pickedObjectSavedColor = 0;
  }
  pick(cssPosition, scene, camera, time) {
    const {pickingTexture, pixelBuffer} = this;

    // eğer seçilmiş bir nesne varsa rengini eski haline getir
    if (this.pickedObject) {
      this.pickedObject.material.emissive.setHex(this.pickedObjectSavedColor);
      this.pickedObject = undefined;
    }

    // görünüm kaydırmasını (view offset) yalnızca farenin altındaki tek bir pikseli temsil edecek şekilde ayarla
    const pixelRatio = renderer.getPixelRatio();
    camera.setViewOffset(
        renderer.getContext().drawingBufferWidth,   // tam genişlik
        renderer.getContext().drawingBufferHeight,  // tam yükseklik
        cssPosition.x * pixelRatio | 0,             // dikdörtgen x
        cssPosition.y * pixelRatio | 0,             // dikdörtgen y
        1,                                          // dikdörtgen genişliği
        1,                                          // dikdörtgen yüksekliği
    );
    // sahneyi render et
    renderer.setRenderTarget(pickingTexture)
    renderer.render(scene, camera);
    renderer.setRenderTarget(null);

    // render işleminin normale dönmesi için görünüm kaydırmasını temizle
    camera.clearViewOffset();
    // pikseli oku
    renderer.readRenderTargetPixels(
        pickingTexture,
        0,   // x
        0,   // y
        1,   // genişlik
        1,   // yükseklik
        pixelBuffer);

    const id =
        (pixelBuffer[0] << 16) |
        (pixelBuffer[1] <<  8) |
        (pixelBuffer[2]      );

    // görüş piramidi boyunca bir ışın gönder
    this.raycaster.setFromCamera(normalizedPosition, camera);
    // ışının kesiştiği nesnelerin listesini al
    const intersectedObjects = this.raycaster.intersectObjects(scene.children);
    if (intersectedObjects.length) {
      // ilk nesneyi seç. En yakın olan budur
      this.pickedObject = intersectedObjects[0].object;

    const intersectedObject = idToObject[id];
    if (intersectedObject) {
      // ilk nesneyi seç. En yakın olan budur
      this.pickedObject = intersectedObject;
      // rengini kaydet
      this.pickedObjectSavedColor = this.pickedObject.material.emissive.getHex();
      // yayma (emissive) rengini yanıp sönen kırmızı/sarı yap
      this.pickedObject.material.emissive.setHex((time * 8) % 2 > 1 ? 0xFFFF00 : 0xFF0000);
    }
  }
}
```

Daha sonra sadece bunu kullanmamız gerekiyor:

```javascript
const pickHelper = new PickHelper();
const pickHelper = new GPUPickHelper();
```

ve ona `scene` yerine `pickScene` (veya `pickingScene`) nesnesini aktarmalıyız:

```javascript
  pickHelper.pick(pickPosition, scene, camera, time);
  pickHelper.pick(pickPosition, pickScene, camera, time);
```

Ve artık şeffaf kısımların içinden seçim yapmanıza izin verecektir:

Umarım bu makale, nesne seçme (picking) işleminin nasıl uygulanacağı konusunda bir fikir vermiştir. Gelecekteki bir makalede nesnelerin fare ile nasıl hareket ettirilip değiştirilebileceğini (manipulate) ele alabiliriz.

---

# Özet

Bu dokümantasyonda Three.js ile 3B varlık yükleme, görsel atmosfer oluşturma, görüntü işleme ve kullanıcı etkileşimi konularının temel teknikleri ele alınmıştır:

- **3D Modelleri Yükleme:** Kompakt yapısı ve hızlı yükleme avantajı nedeniyle önerilen **glTF (`.GLB` / `.GLTF`)** iş akışı, `GLTFLoader` ile sahneye model ekleme adımları ve ölçek, ışıklandırma, doku yolu gibi yaygın sorunların giderilme yöntemleri açıklanmıştır.
- **Arka Planlar ve Gökyüzü Kutuları:** Statik arka plan görsellerinin en-boy oranını korumak için doku `repeat` ve `offset` ayarlarının kullanımı, 3B sahne derinliği için 6 yüzlü **Küp Haritaları (`CubeTextureLoader`)** ve 360 derece panoramik **Eşdikdörtgensel Haritalar (`EquirectangularReflectionMapping`)** ile çevre dokusu oluşturma yöntemleri incelenmiştir.
- **Son İşleme (Post Processing):** Ana sahne render edildikten sonra `EffectComposer` ve ardışık `Pass` (`RenderPass`, `BloomPass`, `FilmPass`, `OutputPass`) zinciriyle ekran efektleri uygulama, `lil-gui` ile `uniform` değerlerini çalışma zamanında kontrol etme ve `ShaderPass` aracılığıyla özel **GLSL** gölgelendiricileri yazma adımları gösterilmiştir.
- **Nesne Seçme (Picking):** Kullanıcının fare veya dokunmatik etkileşimle hangi 3B nesneyi seçtiğini belirlemek için iki yaklaşım karşılaştırılmıştır:
  1. **CPU Tabanlı Raycasting (`THREE.Raycaster`):** Kurulumu basittir ancak çok üçgenli modellerde performans maliyeti oluşturur, shader deformasyonlarını ve dokulardaki şeffaf alanları algılayamaz.
  2. **GPU Tabanlı Picking (`WebGLRenderTarget` ve `setViewOffset`):** Her nesneyi benzersiz bir ID rengiyle `1x1` piksellik ekran dışı hedefe çizerek şeffaf bölgelerin arkasındaki nesneleri bile doğru şekilde seçmeyi sağlar.
