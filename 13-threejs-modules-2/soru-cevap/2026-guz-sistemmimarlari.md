# Three.js Manual — Çalışma Soruları ve Cevap Anahtarı

Bu soru ve cevap seti, **Three.js Manual — Tarayıcıda 3D Render Süreçleri ve Görsellik (2. Grup)** dokümanı temel alınarak hazırlanmıştır.

## Bölüm 1: Duyarlı Tasarım (Responsive Design)

**Soru 1:** Varsayılan bir HTML `<canvas>` elemanının dahili çizim alanı (drawingbuffer) piksel boyutları nedir?

**Cevap:** $300 \times 150$ pikseldir.

**Soru 2:** Sadece CSS ile `<canvas>` etiketine `%100` genişlik ve yükseklik verildiğinde sahnede hangi iki temel görsel bozulma meydana gelir?

**Cevap:** Geometrilerin orantısız biçimde ezilmesi/uzaması (görsel basıklığı/esnemesi) ve fiziksel ekran piksellerinden az çizim yapıldığı için nesnelerin bulanıklaşması (pikselleşme) meydana gelir.

**Soru 3:** Three.js'te tuvalin CSS boyutu ile çizim arabelleği boyutunu eşitlemek için kullanılan `renderer.setSize(width, height, false)` metodundaki `false` argümanının görevi nedir?

**Cevap:** Three.js'in `<canvas>` öğesine doğrudan inline `style="width: ...px; height: ...px"` yazmasını engelleyerek harici CSS kurallarıyla çakışmasını önler.

**Soru 4:** Tuval yeniden boyutlandırıldığında perspektif kameranın görüntüsünün basık veya esnemiş görünmesini engellemek için hangi iki özellik güncellenmelidir?

**Cevap:** Kameranın en-boy oranı (`camera.aspect`) güncellenmeli ve projeksiyon matrisi (`camera.updateProjectionMatrix()`) yeniden hesaplanmalıdır.

**Soru 5:** `camera.updateProjectionMatrix()` metodu ne işe yarar ve hangi durumlarda çağrılması zorunludur?

**Cevap:** Kameranın projeksiyon matrisini güncellenen parametrelere göre yeniden hesaplar; en-boy oranı (`aspect`), görüş alanı (`fov`) veya kesme düzlemleri (`near`/`far`) değiştirildiğinde çağrılması zorunludur.

**Soru 6:** Retina ve yüksek yoğunluklu (HD-DPI) ekranlarda keskin görüntü elde etmek için piksel hesabı yapılırken hangi pencere (window) özelliği çarpan olarak kullanılır?

**Cevap:** `window.devicePixelRatio` özelliği kullanılır.

**Soru 7:** Mobil cihazlarda `window.devicePixelRatio` değerini doğrudan kullanmak GPU üzerinde nasıl bir etki yaratır?

**Cevap:** GPU yükünü 4 ila 9 kat artırarak ciddi performans düşüşüne ve aşırı batarya tüketimine yol açabilir.

**Soru 8:** Yüksek yoğunluklu ekranlarda aşırı performans kaybı ve batarya tüketimini önlemek amacıyla piksel oranı genellikle hangi matematiksel formül ile sınırlandırılır?

**Cevap:** `Math.min(window.devicePixelRatio, 2)` formülü ile sınırlandırılır.

**Soru 9:** `canvas.clientWidth` ile `canvas.width` arasındaki temel fark nedir?

**Cevap:** `canvas.clientWidth` öğenin ekrandaki CSS görüntüleme genişliğini belirtirken, `canvas.width` WebGL dahili çizim arabelleğinin (drawingbuffer) gerçek çözünürlük piksel genişliğini belirtir.

**Soru 10:** `resizeRendererToDisplaySize` fonksiyonunun render döngüsünde her karede çalışmasına rağmen yalnızca boyut değiştiğinde işlem yapması hangi koşul kontrolüyle sağlanır?

**Cevap:** `canvas.width !== width || canvas.height !== height` karşılaştırması yapılarak tuvalin dahili çizim boyutu ile CSS boyutu farklı olduğunda işlem yapılması sağlanır.

## Bölüm 2: Materyaller (Materials)

**Soru 11:** Sahneye herhangi bir ışık eklenmediğinde bile yüzeyi görünür kalabilen temel Three.js materyali hangisidir?

**Cevap:** `MeshBasicMaterial` materyalidir.

**Soru 12:** Hangi materyal türü en yüksek performansa sahiptir ve çoğunlukla tel kafes (wireframe) veya arayüz çizimlerinde tercih edilir?

**Cevap:** `MeshBasicMaterial`.

**Soru 13:** `MeshLambertMaterial` ışığı nasıl hesaplar (vertex mi, fragment mi) ve yüzeyde ne tür bir yansıma oluşturur?

**Cevap:** Köşe (vertex) bazlı dağınık ışık hesabı yapar ve keskin parlama noktaları (specular) barındırmayan mat bir yansıma oluşturur.

**Soru 14:** `MeshPhongMaterial` üzerinde noktasal parlama (specular highlight) büyüklüğünü ve keskinliğini yöneten parametre hangisidir?

**Cevap:** `shininess` parametresidir.

**Soru 15:** `MeshPhongMaterial` içindeki `specular` özelliği neyi tanımlar?

**Cevap:** Yüzeyden yansıyan noktasal parıltının/ışığın rengini tanımlar.

**Soru 16:** Fizik Tabanlı Render (PBR) standardını temel alan ve performans/gerçekçilik dengesi sunan materyal sınıfı hangisidir?

**Cevap:** `MeshStandardMaterial` sınıfıdır.

**Soru 17:** PBR materyallerindeki `roughness` (pürüzlülük) parametresinin $0.0$ ve $1.0$ değerleri yüzey görünümünde neyi ifade eder?

**Cevap:** $0.0$ değeri ayna benzeri pürüzsüz ve net yansımayı, $1.0$ değeri ise ışığı tamamen dağıtarak oluşan mat yüzeyi ifade eder.

**Soru 18:** PBR materyallerindeki `metalness` parametresi $0.0$ ve $1.0$ değerlerini aldığında yüzey malzemesi nasıl sınıflandırılır?

**Cevap:** $0.0$ değeri plastik veya ahşap gibi dielektrik (ametal) yüzeyleri, $1.0$ değeri ise iletken/saf metalik yüzeyleri simgeler.

**Soru 19:** Araba boyası, cam ve su gibi karmaşık fiziksel geçirgenlik ve kaplama katmanları gerektiren durumlarda hangi gelişmiş materyal türü seçilmelidir?

**Cevap:** `MeshPhysicalMaterial` seçilmelidir.

**Soru 20:** Bir materyalin saydam olabilmesi ve `opacity` değerinin geçerli sayılması için hangi mantıksal ayarın `true` yapılması şarttır?

**Cevap:** `transparent: true` ayarının yapılması şarttır.

**Soru 21:** Bir geometrinin hem iç yüzeyinin hem de dış yüzeyinin render edilmesi için `material.side` özelliğine hangi Three.js sabiti atanmalıdır?

**Cevap:** `THREE.DoubleSide` sabiti atanmalıdır.

## Bölüm 3: Kaplamalar ve Dokular (Textures)

**Soru 22:** Three.js'te harici görsel dosyalarını (JPG, PNG) doku olarak yüklemek için hangi yükleyici sınıfı kullanılır?

**Cevap:** `THREE.TextureLoader` sınıfı kullanılır.

**Soru 23:** `TextureLoader.load()` fonksiyonunun aldığı geri çağırma (callback) parametreleri sırasıyla hangi olayları dinler?

**Cevap:** Sırasıyla yükleme tamamlandığında (`onLoad`), ilerleme olduğunda (`onProgress`) ve yükleme hatası oluştuğunda (`onError`) tetiklenen fonksiyonları dinler.

**Soru 24:** Bir dokunun yüzey üzerinde karo şeklinde tekrarlanabilmesi için `wrapS` ve `wrapT` özelliklerine hangi değer atanmalıdır?

**Cevap:** `THREE.RepeatWrapping` sabiti atanmalıdır.

**Soru 25:** `texture.wrapS` dokunun hangi eksendeki (U mu, V mi) sarma davranışını kontrol eder?

**Cevap:** Yatay eksendeki (U koordinatı) sarma davranışını kontrol eder.

**Soru 26:** Bir dokuyu yüzey üzerinde $4 \times 4$ defa tekrarlatmak için hangi kod satırı çalıştırılmalıdır?

**Cevap:** `texture.repeat.set(4, 4);` çalıştırılmalıdır.

**Soru 27:** `texture.offset.set(0.5, 0.5)` komutu doku haritası üzerinde nasıl bir değişiklik yapar?

**Cevap:** Dokuyu yüzey koordinatlarında hem yatay hem de dikey eksende yarım birim (0.5) öteler/kaydırır.

**Soru 28:** `texture.rotation = Math.PI / 4` ifadesi kaplamayı kaç derece döndürür?

**Cevap:** 45 derece ($\pi / 4$ radyan) döndürür.

**Soru 29:** PBR materyalinde temel renk desenini atamak için hangi doku haritası kanalı (`map`, `normalMap`, vb.) kullanılır?

**Cevap:** `map` kanalı (Albedo / Base Color) kullanılır.

**Soru 30:** Yüzeydeki mikroskobik çatlak, delik ve köşe gölgelerini simüle etmek için hangi doku haritası tercih edilir?

**Cevap:** `aoMap` (Ambient Occlusion Map) tercih edilir.

**Soru 31:** `normalMap` (Normal Haritası) geometrinin poligon sayısını artırmadan nasıl derinlik yanılsaması oluşturur?

**Cevap:** Piksel bazında RGB renk kanallarını $X, Y, Z$ yüzey normalleri olarak yorumlayarak ışığın yüzeyden yansıma açısını değiştirir; böylece geometri değişmeden yüzeyde çentik ve derinlik yanılsaması oluşur.

**Soru 32:** Normal haritasındaki RGB renk kanalları 3D uzayda hangi vektörel bileşenlere karşılık gelir?

**Cevap:** Kırmızı (R) $X$, Yeşil (G) $Y$, Mavi (B) $Z$ ekseni yüzey normallerini temsil eder.

## Bölüm 4: Işıklar ve Aydınlatma Türleri (Lights)

**Soru 33:** Sahnede belirli bir kaynağı veya yönü olmayan, tüm nesneleri her açıdan eşit aydınlatan ışık türü hangisidir?

**Cevap:** `AmbientLight` (Ortam Işığı).

**Soru 34:** `AmbientLight` tek başına neden hacimsel derinlik hissi veya gölge oluşturamaz?

**Cevap:** Yönsüz olduğu ve sahnedeki tüm yüzeylere her doğrultudan homojen vurduğu için kontrast, gölge ve parlaklık farkı üretemez.

**Soru 35:** Gökyüzü ve zemin yansıması olmak üzere iki farklı rengi harmanlayarak açık hava ortamını simüle eden ışık türü hangisidir?

**Cevap:** `HemisphereLight` (Yarımküre Işığı).

**Soru 36:** Güneş ışığı gibi sonsuz uzaklıktan gelen birbirine paralel ışınları modellemek için hangi ışık sınıfı kullanılır?

**Cevap:** `DirectionalLight` (Yönsel Işık).

**Soru 37:** Bir `DirectionalLight` kaynağının yöneldiği hedefi değiştirmek için ışığın hangi alt nesnesi konumlandırılmalıdır?

**Cevap:** `dirLight.target` nesnesi (özellikle `dirLight.target.position`) ayarlanmalı ve sahneye eklenmelidir.

**Soru 38:** Bir ampul veya mum alevi gibi tek bir noktadan 360 derece küresel olarak yayılan ışık kaynağı hangisidir?

**Cevap:** `PointLight` (Noktasal Işık).

**Soru 39:** `THREE.PointLight` oluşturulurken parametre olarak verilen değerler sırasıyla neleri ifade eder?

**Cevap:** Sırasıyla ışık rengi (`color`), ışık şiddeti (`intensity`), maksimum etki mesafesi (`distance`) ve zayıflama/sönümlenme katsayısını (`decay`) ifade eder.

**Soru 40:** Tiyatro projektörü gibi koni şeklinde ışık saçan kaynak hangisidir?

**Cevap:** `SpotLight` (Spot Işığı).

**Soru 41:** `SpotLight` nesnesindeki `penumbra` parametresi neyi ayarlar ve hangi değer aralığını alır?

**Cevap:** Işık konisinin kenar yumuşaklığını/geçiş sertliğini ayarlar; $0$ ile $1$ arasında değer alır.

**Soru 42:** Three.js'te gölge hesaplamalarının varsayılan olarak kapalı gelmesinin temel nedeni nedir?

**Cevap:** Her karede derinlik haritalarının (shadow map) hesaplanmasının GPU ve işlemci açısından yüksek maliyetli olmasıdır.

**Soru 43:** Dinamik gölgeleri açmak için `renderer` üzerinde hangi özellik `true` yapılmalıdır?

**Cevap:** `renderer.shadowMap.enabled = true;` yapılmalıdır.

**Soru 44:** Daha pürüzsüz ve yumuşak kenarlı gölgeler elde etmek için `renderer.shadowMap.type` özelliğine hangi filtreleme algoritması atanır?

**Cevap:** `THREE.PCFSoftShadowMap` atanır.

**Soru 45:** Bir nesnenin zemine gölge düşürmesi ve zeminin bu gölgeyi üzerinde göstermesi için sırasıyla hangi mantıksal özellikler (`castShadow` / `receiveShadow`) aktif edilmelidir?

**Cevap:** Gölge üretecek nesne için `mesh.castShadow = true`, gölgeyi yüzeyinde kabul edecek zemin için `ground.receiveShadow = true` yapılmalıdır.

## Bölüm 5: Kameralar ve Kontroller (Cameras)

**Soru 46:** İnsan gözünün derinlik algısını taklit eden ve uzaktaki nesneleri daha küçük gösteren kamera türü hangisidir?

**Cevap:** `PerspectiveCamera` (Perspektif Kamera).

**Soru 47:** `PerspectiveCamera` yapıcısındaki `fov` (Field of View) parametresi neyi ifade eder ve birimi nedir?

**Cevap:** Dikey görüş alanını (görüş açısını) ifade eder ve derece cinsindendir.

**Soru 48:** `PerspectiveCamera` parametrelerindeki `near` ve `far` düzlemleri ne anlama gelir?

**Cevap:** `near` kameranın çizime dahil edeceği en yakın kesme düzlemini, `far` ise en uzak kesme düzlemini belirtir; bu iki sınırın dışındaki geometriler ekrana çizilmez.

**Soru 49:** 3D grafiklerde "Z-Fighting" (derinlik arabelleği çakışması ve yüzey titremesi) sorunu neden kaynaklanır?

**Cevap:** `near` değerinin aşırı küçük ve `far` değerinin aşırı büyük tutulması sonucu derinlik arabelleğinin (Z-Buffer) sayısal hassasiyetini kaybetmesi ve birbirine çok yakın yüzeylerin çizim önceliğini ayırt edememesinden kaynaklanır.

**Soru 50:** Nesnelerin kameraya olan mesafesinden bağımsız olarak her zaman aynı ölçekte çizildiği (perspektif küçülmenin olmadığı) kamera türü hangisidir ve hangi alanlarda yaygın kullanılır?

**Cevap:** `OrthographicCamera` (Ortografik Kamera) olup; 2D oyunlar, teknik CAD çizim araçları ve izometrik şehir kurma simülasyonlarında yaygın kullanılır.