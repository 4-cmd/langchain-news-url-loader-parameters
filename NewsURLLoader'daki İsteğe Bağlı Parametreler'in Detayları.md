### 🐇 NewsURLLoader'daki İsteğe Bağlı Parametreler

#### `text_mode: bool = True`

Haber içeriklerinin düz metin (`True`) veya HTML (`False`) formatında yüklenmesini belirler.

`True` değeri, RAG sistemlerinde metin parçalama (chunking) ve embedding işlemlerine doğrudan aktarılabilecek temiz metin içeriği elde etmek için tercih edilir.

HTML etiketleri ve sayfa yapısı üzerinde ayrıca işlem yapılması gereken senaryolarda `False` değeri daha uygun olabilir.

---

#### `nlp: bool = True`

Haber içerikleri üzerinde özet çıkarma ve anahtar kelime belirleme gibi doğal dil işleme işlemlerinin uygulanmasını sağlar.

`True` değeri, haberlerin özet ve anahtar kelime gibi ek bilgilerinin de elde edilmesini sağlayarak içeriklerin analiz edilmesini kolaylaştırır.

Ek NLP işlemleri işlem süresini ve kaynak tüketimini artırabilir; ayrıca ilgili NLP bağımlılıklarının kurulu olmasını gerektirebilir.

---

#### `continue_on_failure: bool = True`

Bir haber URL'sinin yüklenmesi başarısız olduğunda diğer URL'lerin işlenmeye devam edilmesini belirler.

`True` değeri, birden fazla haber URL'sinin toplu olarak işlendiği senaryolarda tek bir bağlantı hatasının bütün yükleme sürecini durdurmasını önlemek için tercih edilir.

Bu ayar etkin olduğunda başarısız URL'ler nedeniyle bazı haberlerin yüklenemediği fark edilmeyebilir; bu nedenle hata kayıtlarının ayrıca takip edilmesi gerekir.

---

#### `show_progress_bar: bool = True`

Haber URL'leri yüklenirken işlem ilerlemesini gösteren bir `tqdm` ilerleme çubuğunun görüntülenmesini sağlar.

`True` değeri, özellikle çok sayıda haber URL'sinin işlendiği uzun süren görevlerde işlemin mevcut durumunu takip etmeyi kolaylaştırır.

Bu özelliğin kullanılabilmesi için `tqdm` paketinin kurulu olması gerekir.

---

#### `newspaper_kwargs`

Newspaper kütüphanesinin `Article` sınıfına iletilecek ek yapılandırma parametrelerini anahtar-değer çiftleri şeklinde tanımlamak için kullanılır.
