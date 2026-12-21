# **Three.js Çalışma Soruları ve Cevap Anahtarı** 

14 Soru • Koyu Vurgulu Doğru Cevaplar • Kısa Açıklamalar 

**SORU 1 / 14** 

## **1. Ekranda ilk çalışan 3D sahneyi (Creating a Scene) görmek için mutlaka oluşturulması gereken üç temel bileşen nedir?** 

**A) Scene, Camera ve Renderer   ✓** 

B) Işık, Gölge ve Sis 

C) Geometri, Ses ve Fizik 

D) Texture, Fog ve Sprite 

**Açıklama:** 

Ekrana bir 3D görüntü çizebilmek için nesnelerin duracağı bir sahneye (Scene), sahneye bakacak bir gözlemciye (Camera) ve bunları hesaplayıp ekrana basacak bir motor birimine (Renderer) ihtiyaç vardır. 

**SORU 2 / 14** 

## **2. Three.js kütüphanesini modern bir web projesine kurmanın (Installation) en yaygın yolu nedir?** 

**A) npm install three veya ES Modules importmap kullanmak   ✓** 

B) Bilgisayara Photoshop kurmak 

C) Sadece CSS dosyası bağlamak 

D) Tarayıcıya eklenti yüklemek 

**Açıklama:** 

Modern web geliştirmede paket yöneticileri (NPM) veya doğrudan tarayıcı üzerinden modül yüklemeyi sağlayan importmap yapısı standart kurulum yöntemidir. 

**SORU 3 / 14** 

## **3. Tarayıcının WebGL destekleyip desteklemediğini kontrol etmek için hangi araç kullanılır?** 

**A) WebGL Compatibility Check (WebGL.isWebGL2Available)   ✓** 

B) OrbitControls 

C) GLTFLoader 

D) Stats.js 

**Açıklama:** 

Three.js eklentileri arasında yer alan WebGL modülü, kullanıcının cihazının ve tarayıcısının WebGL 2 teknolojisini destekleyip desteklemediğini denetler. 

**SORU 4 / 14** 

## **4. WebGL'in yerini almaya başlayan, modern ekran kartlarının gücünü çok daha verimli kullanan yeni nesil grafik arayüzü hangisidir?** 

**A) WebGPU (WebGPURenderer)   ✓** 

B) WebAudio 

C) WebRTC 

D) WebSockets 

**Açıklama:** 

WebGPU, modern GPU mimarilerine çok daha doğrudan erişim sağlayarak WebGL'e kıyasla hem daha yüksek performanslı grafik işleme hem de genel amaçlı GPU hesaplamaları sunar. 

**SORU 5 / 14** 

## **5. Sanal gerçeklik (VR) ve artırılmış gerçeklik (AR) deneyimleri oluşturmak için Three.js hangi API'yi kullanır?** 

**A) WebXR   ✓** 

B) WebGL1 

C) Canvas2D 

D) SVG 

**Açıklama:** 

WebXR Device API, web tarayıcılarının VR başlıkları ve AR destekli mobil cihazlarla iletişim kurarak sürükleyici deneyimler sunmasını sağlayan standarttır. 

**SORU 6 / 14** 

## **6. Görüntü işlendikten sonra üzerine parlama (bloom), bulanıklık veya renk düzeltme gibi sinematik efektler ekleme işlemine ne ad verilir?** 

**A) Post-Processing   ✓** 

B) Raycasting 

C) Matrix Transformations 

D) Color Management 

**Açıklama:** 

Sahne kamera açısından render edildikten sonra elde edilen 2D görüntü üzerine (genellikle EffectComposer aracılığıyla) uygulanan son işlem filtreleridir. 

**SORU 7 / 14** 

## **7. 3D sahnenin arka planına 360 derecelik gökyüzü veya çevre görüntüsü ekleme tekniğine ne ad verilir?** 

**A) Skybox   ✓** 

B) Fog 

C) Wireframe 

D) Billboards 

**Açıklama:** 

Sahneyi dev bir küp veya küre içine alıp iç yüzeyine 360 derecelik çevre dokusu kaplayarak sonsuz bir gökyüzü veya ufuk derinliği oluşturma yöntemidir. 

**SORU 8 / 14** 

## **8. Blender veya Maya gibi 3D modelleme programlarından dışa aktarılan modelleri Three.js'e yüklemek için en çok önerilen dosya formatı hangisidir?** 

**A) .GLTF / .GLB   ✓** 

B) .PSD 

C) .MP4 

D) .TXT 

### **Açıklama:** 

3D'nin JPEG'i olarak adlandırılan bu format; dokuları, materyalleri ve animasyonları tek dosyada optimize şekilde sakladığı için web ortamında en hızlı çalışan standarttır. 

**SORU 9 / 14** 

## **9. Tarayıcı penceresi küçültülüp büyütüldüğünde görüntünün bozulmaması için (Responsive Design) hangi olay dinlenir?** 

**A) resize   ✓** 

B) click 

C) scroll 

D) keydown 

**Açıklama:** 

Pencere boyutu değiştiğinde tetiklenen window.addEventListener('resize', ...) olayı ile kameranın en-boy oranı (aspect) ve renderer boyutları güncellenerek esneme önlenir. 

**SORU 10 / 14** 

## **10. Tüm 3D nesneleri, ışıkları ve kameraları içine yerleştirdiğimiz ana kapsayıcı sınıf hangisidir?** 

**A) Scene   ✓** B) Group C) Mesh 

D) Camera 

**Açıklama:** 

Sahne grafiğinin (scene graph) en üst kök düğümüdür; ekranda var olmasını istediğimiz tüm varlıklar .add() metoduyla buraya eklenir. 

**SORU 11 / 14** 

## **11. Küp veya dikdörtgen prizma şeklinde temel bir 3D geometri oluşturmak için hangi sınıf kullanılır?** 

**A) BoxGeometry   ✓** 

B) TorusGeometry 

C) PlaneGeometry 

D) SphereGeometry 

**Açıklama:** 

Genişlik, yükseklik ve derinlik parametreleri alarak üç boyutlu kutu veya küp formunda köşe noktaları (vertices) üreten temel geometri sınıfıdır. 

**SORU 12 / 14** 

## **12. Zemin veya duvar gibi düz, iki boyutlu bir yüzey oluşturmak için hangi geometri sınıfı kullanılır?** 

**A) PlaneGeometry   ✓** 

B) BoxGeometry 

C) CircleGeometry 

D) TubeGeometry 

**Açıklama:** 

Kalınlığı olmayan, yalnızca genişlik ve yükseklikten oluşan düz bir dikdörtgen yüzey (düzlem) oluşturmak için kullanılır. 

**SORU 13 / 14** 

## **13. Birden fazla 3D nesneyi tek bir çatı altında toplayıp birlikte hareket ettirmeyi veya döndürmeyi sağlayan sınıf hangisidir?** 

**A) Group   ✓** 

B) Mesh 

C) BufferAttribute 

D) Scene 

**Açıklama:** 

İçine eklenen alt nesnelerin konum, ölçek ve dönme değerlerini tek bir ebeveyn (parent) ekseni üzerinden topluca yönetmeyi kolaylaştırır. 

**SORU 14 / 14** 

## **14. Dışarıdan bir resim dosyasını (.jpg, .png) doku (kaplama) olarak yüklemek için hangi sınıf kullanılır?** 

**A) TextureLoader   ✓** 

B) AudioLoader 

C) FileLoader 

D) ObjectLoader 

**Açıklama:** 

Görsel dosyalarını asenkron olarak okuyup materyallerin yüzeyine (map vb.) kaplanabilecek Texture nesnelerine dönüştürür. 

