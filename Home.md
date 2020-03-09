___**Yazılım Yaşam Döngüsü**___
___**Geliştirdiğimiz bir yazılımın başlangıcından sonuna kadarki evreyi yazılım yaşam döngüsü olarak adlandırırız.**___
___**Aynı bir insanınınki gibi doğma, büyüme, yaşlılık ve ölüm gibi safhaları vardır diyebiliriz yani tam olarak insana benzetmemiz doğru olmaz ama oldukça yakın bir örnek. Sanılanın aksine bir yazılım projesi sadece sabahlara kadar bilgisayar başında kodlamadan geçmez. Oldukça basit bir proje bile planlama, analiz, tasarım, üretim, test ve bakım aşamalarından geçer. Ayrıca bu aşamalar bir kez tamamlandıktan sonra dahi yazılım yaşam döngüsü tamamlanmayabilir. Bu aşamalar birbirine adeta zincir gibi bağlı oldukları için bunları döngü halinde düşünüp, döngü halinde değerlendirmemiz gerekir. Gerek proje tamamlandıktan sonra gelecek istekler olsun, gerek projeye ekstra dahil edilecek kısımlar konular vs. Bu döngü devam edecektir. İşte tam da bu yüzden bu olaya yazılım yaşam döngüsü adını veriyoruz.**___
___**Yazılım yaşam döngüsü aşağıda modellenmiştir.**___
___**Kısaca bu döngüdeki aşamalardan bahsetmek gerekirse;**___
___**Planlama: Yazılım yaşam döngüsünün başlangıcıdır. Diğer aşamalara hazırlık olarak da nitelendirebiliriz. Çünkü diğer aşamaların nasıl ne şekilde ne tarz da yapılacağı bu aşamada belirlenir. İzlenecek yol ve bu yolda ihtiyacımız olan materyaller de yine aynı şekilde bu aşamada belirlenip temin edilir.**___
___**Analiz: Bu aşamanın önemi yazılım yaşam döngüsü için yadsınamaz. Bu aşamada projenin işlevleri detaylıca belirlenir. Bu sonuçlara yönelik ihtiyaçlar ortaya çıkarılıp talepler oluşturulur. Projenin tüm ayrıntılarını ortaya çıktığı aşamadır.**___
___**Tasarım: Bu aşama ise projenin parçalara ayrılıp, parçalar adımlar halinde çözüm yolu oluşturulup yazılım yaşam döngüsü boyunca gidilecek plan belirlenir. Projenin planlanmasının yanı sıra dokümantasyon edilmesini de içerir. Tasarım dokümanında proje bilgileri, sistem tasarım bilgileri, tasarım detayları, veri modeli, kullanıcı ara yüz tasarımları, tasarım dokümanının amacı, yazılım geliştiricinin yazılımını geliştirirken referans alacağı teknik bir dokümantasyona sahip olması gerekliliğidir.**___
___**Üretim: Yazılım yaşam döngüsünü buraya kadar olan kısmını yani planlama, analiz ve tasarımın yapılacak işlemlerini detaylı olarak belirlenen projenin geliştirme aşamasıdır. Bu noktadan sonra analiz işlemi yapılmamalı önceden tasarımda belirlenen plana sabit kalınmalıdır.**___
___**Test: Yazılım yaşam döngüsünün üretime kadarki kısmı tamamlandıktan sonra müşterinin eline geçmeden önce ekipteki test için çalışanlar tarafından beta testlerinin gerçekleştirildiği aşamadır. Amaçlanan ise olası hataların müşterinin karşılaşmasından önce giderilip olabildiğince hatasız bir yazılım örneği sunmaktır.**___
___**Bakım: Yazılım kullanıcıya teslim edildikten sonra olası hataların giderilmesi, yazılımın iyileştirilmesi, yazılımın güncellenmesi için oluşturulan adımdır. Bu aşamada kullanıcılarının isteği doğrultusunda gerçekleşen değişiklikler yapılır.**___
___**Gelişigüzel Yazılım Modeli**___
___**Herhangi bir yöntem gözetmeksizin plansız yapılır. Takip edilebilirliği ve bakımı çok zordur. Günümüzde kullanılmaz. Tek kişilik üretim ortamı vardır. Sadece basit programlar yapılır.**___
___**Avantajları**___
___***Basit ve komplike olmayan programlar için avantajlı diyebiliriz**___
___***Planlama ve tasarım aşaması olmadığı için hızlı olarak adlandırabiliriz.**___
___**Dezavantajları**___
___***Plan ve program yapılmaz.**___
___***Tek kişi çalışabilir.**___
___***Bakımı çok zordur.**___
___***Takip edilebilirliği yok denecek kadar azdır.**___
___**Kodla ve Düzelt Yazılım Modeli**___
___**Resmi olmayan bir ürün fikriyle başlayıp ürün teslim edilebilir hale gelene kadar kodlanır.**___
___**Avantajları**___
___***Gelişigüzel yazılım modeli gibi planlamaya ihtiyaç duymaz.**___
___***Prototip olarak kullanılabilir.**___
___***Aşamalar hızlı geçilir.**___
___***Herkes tarafından rahatlıkla kullanılabilir.**___
___**Dezavantajları**___
___***Planlı değildir.**___
___***Kaynak planlaması yoktur.**___
___***Bitiş süresi tahmin edilemez.**___
___***Hataların bulunması ve düzeltilmesi zor aynı zamanda maliyetlidir.**___
___***Kodlar kullanıcının isteğine uygun yazılamayabilir.**___
___**Çağlayan Yaşam Döngü Modeli**___
___**Bilinen en eski döngü modelidir. Aynı zamanda geçmişte en popüler olanda budur. Yine aynı şekilde en temel döngü modeli olarak Çağlayan modelini örnek verebilir. Geleneksel döngü modeli olarak da bilinir. Günümüzde kullanımı gittikçe azalmaktadır. Geleneksel yazılım metotlarında bu aşamalar şelale modelinde olduğu gibi lineer olarak işler. Her aşama başlangıç noktasında bir önceki aşamanın ürettiklerini bulur. Kendi bünyesinde değişiklikler doğrultusunda teslim aldıklarını bir sonraki safhanın kullanabileceği şekilde değiştirir. Öncelikle gereksinimler belirlenir. Sonrasında sistem ve yazılım araştırması yapılır. Beraberinde kodlama ve parça test etme etapları gerçekleştirilir. Yapıyı birleştirme ve sistemi test etme yapıldıktan sonra da sistemin bakım ve idamesi sağlanır. Bu modelin kullanışlılığını azaltan bazı unsurlar vardır. Gerçek hayattaki projeler genelde tekrar üstünden gitmenin gerektiği projelerdir. Bütünde yazılımın başlangıcından müşteriye ulaşmasında geçen zaman oldukça uzundur. İhtiyaç tanımlamaları çoğu kez doğ ve gerektiği şekilde yapılmadığından dolayı, hataların düzeltilmesi, eksiklerin giderilmesi, yazılımın güncelleştirilmesi gibi konularda maliyet oldukça artar. Müşterinin ürüne ulaşma süresinin artması, projenin bitmeyeceği ve devamlı gider merkezi boyutuna geldiği düşüncesini artırmaktadır.**___
___**Avantajları**___
___***Oldukça kullanışlı ve basittir.**___
___***Proje aşamalara ayrıldığından iş bölümü ve iş planı kolaylıkla yapılır.**___
___***Projenin takip edilebilirliği kolaylaşır.**___
___**Dezavantajları**___
___***Karmaşık ve nesne yönelimli projeler için uygun değildir.**___
___***Devam eden ve uzun projeler için yetersiz kalabilir.**___
___***Projede gerçekleşebilecek ani değişikliklere hazır değildir.**___
___***Katı bir modeldir.**___
___***Yapılan değişiklikler büyük oranda maliyeti arttırır.**___
___***Müşteri memnuniyeti sağlamak zordur çünkü gelişim ve değişim müşterinin istediği şekilde olmayabilir.**___
___***Kullanıcı sürecin içinde yer almadığı için bu durum yazılım tamamlandıktan sonraki geri dönüşleri arttırır.**___
___**V Yazılım Modeli**___
___**Bu modelin temel çıktıları olarak 1-Kullanıcı Modeli, 2-Mimari Model ve 3-Gerçekleştirim Modeli olarak sıralayabiliriz.**___
___**1-Kullanıcı Modeli**___
___**Geliştirme sürecinin kullanıcı ile olan ilişkilerini içeren modeldir. Sistemle alakalı detaylar gereksinimler belirlenir ve planlar belirlenir.**___
___**2-Mimari Model**___
___**Sistem tasarımı ve oluşacak alt sistem ile tüm sistemin sınama işlemlerine ilişkin işlevler.**___
___**3-Gerçekleştirim Modeli**___
___**Yazılım modüllerinin kodlanması ve test edilmesini içerir.**___
___**Avantajları**___
___***Belirsizliklerin az, müşteri isteğinin belli olduğu iş projeleri için biçilmiş kaftandır.**___
___***Model, müşteri ile etkileşim halindedir.**___
___***Doğrulama ve onaylama planları erken aşamalarda uygulanır.**___
___***Doğrulama ve onaylama sadece son üründe değil tüm teslim edilebilir ürünlerde uygulanır.**___
___***Proje yönetimi kolaydır.**___
___***Kullanımı da aynı şekilde kolaydır.**___
___**Dezavantajları**___
___***Aynı zamanda gerçekleştirilebilecek olaylara kolay imkan tanımaz.**___
___***Aşamalar arasında tekrarlamaları kullanamaz.**___
___***Risk çözümleme içermez.**___
___***Geliştirme devam ettikçe iş ve ürün gereksinimleri artar.**___
___***Son ürüne ulaşma diğer aşamalara nazaran daha meşakkatlidir.**___
___**Spiral Model**___
___**Modelin geçirdiği aşamalar şu şekildedir; Planlama ardından Risk Analizi ve Üretim en son ise Kullanıcı Değerlendirmesi ile sonlanır. Risk Analizi olgusu ön plandadır. Her bir döngü bir fazı tasvir eder. Direkt tanımlama, tasarım vs. gibi bir faz yoktur. Lineer bir yinelemeli yaklaşım vardır. Prototip yaklaşımı vardır.**___
___**Avantajları**___
___***Kullanıcılar sistemi erken görebilirler.**___
___***Geliştirmeyi parça parça hale getirip en riskli kısımları önce gerçekleştirip sonradan gerçekleşmesi olası hataları spiral modele özgü olarak çözer.**___
___***Pek çok yazılım modelinin karışımıdır.**___
___***Riske duyarlı yaklaşımı sayesinde hata payı azalır.**___
___***Hataları erken gidermeye odaklanır.**___
___**Dezavantajları**___
___***Küçük ve komplike olmayan projeler için maliyeti yüksek sayılır diyebiliriz.**___
___***Komplekstir.**___
___***Spiral sonsuz döngüye sıkışabilir.**___
___***Ara adımların fazlalığı dokümantasyon masrafını arttırır.**___
___***Kontrat tabanlı yazılıma uymaz.**___
___***Yazılımın içten geliştirileceğini varsayan bir döngüdür.**___
___***Öznel risk değerlendirme deneyimine dayanır.**___
___**Artımsal Geliştirme Süreç Modeli**___
___**Üretilen her bir yazılım sürümü diğerini kapsayacak ve giderek fazlalaşan adete işlev içerecek şekilde modernleştirilir. Bir taraftan kullanım, diğer taraftan üretim yapılır. Eğer ki müşterinin ürünlerinde değişikliğe ihtiyacı varsa, artımlı model ihtiyaç olan bu değişikliğe ayak uydurmak için en uygun döngüdür. Bu model genel itibariyle bir takvime bağlı kalıp yazılımı parça parça ayırıp geliştirip teslim etmeye dayanır. Her bir yeni sürüm öncekinin üstüne yenilikler getirilmesi öngörülür. Artımsal model yazılım geliştirmenin kısıtlı sayıda çalışanla işin yapılmasını sağlama gibi bir üstünlüğü vardır. Ayrıca çalışanlar da her artırım geçildiğinde uygulama alanına ilişkin daha çok deneyim kazanmış olurlar. Önceki ürünlerdeki değişiklikler göz önünce bulundurulmaz. Yeniden kullanılabilir bir ürün fonksiyonellik sağlamış bir şekilde tüm döngülerin sonunda ortaya çıkar.**___
___**Avantajları**___
___***Sistem için gerekli olan koşullar müşteri ile belirlenir.**___
___***Gereksinimlerin önemine göre teslim tarihi verilir.**___
___***En önemli gereksinimleri karşılayan bir sistem geliştirilir.**___
___***Erken arttırımlar prototip gibi davranarak, gereksinimlerin daha iyi anlaşılmasını sağlar.**___
___***Tüm projenin başarısız olma riskini düşürür.**___
___***Test edilme imkanı artar.**___
___***Böl ve Yönet yaklaşımıdır.**___
___**Dezavantajları**___
___***Artımları tanımlamak için tüm sistemin tanımlanmasına ihtiyaç vardır.**___
___***Gereksinimleri doğru boyuttaki arttırımlara atamak bazen zor olabilir.**___
___***Deneyimli yazılımcı gerektirir.**___
___***Artımların kendi içlerinde tekrarlamalara izin verilmez.**___
___**Evrimsel Geliştirme**___
___**Bu model ilk tam ölçekli olan modeldir. Başarısı ise ilk evrimin başarısına bağlıdır diyebiliriz. Tüm aşamalarda üretilen ürünler üretildikleri yer için tam fonksiyonelliği içermektedir. Zayıf yanıysa değişiklik denetimine sahip olmamasıdır. Modelin yapılandırma, kalite, sürüm ve değişiklik yönetimi biraz problemlidir. Coğrafik olarak geniş alana yayılmış, çok birimli organizasyonlar için önerilmektedir. Her aşamada üretilen ürünler üretildikleri alan için tam işlevsellerdir.**___
___**Avantajları**___
___***Kullanıcıların kendi gereksinimlerini daha iyi anlamalarını sağlar.**___
___***Sürekli değerlendirme erken aşamalardaki geliştirme risklerini azaltır.**___
___***Hatalar azalır.**___
___**Dezavantajları**___
___***Düzenli bir şekilde teslim edilebilir ürün yoktur çünkü ürün sürekli gelişim içindedir.**___
___***Sürekli olarak evrim yazılımın karaktersel yapısına zarar verir.**___
___***Bakımı zordur.**___
___***Yazılım gereksinimi yenilenmelidir.**___
___**Prototipleme**___
___**Gereksinimler hızlıca toplanarak işe başlanılır. Geliştiriciler ve kullanıcılar aynı masa etrafında buluşarak yazılımdan elde edilecek bütün çıktılara, bu çıktılar için gerekli girdilerin nasıl sağlanacağına, nasıl korunacağına, hangi işlemlere uğrayacağına karar verirler. Daha sonra hızlıca yapılan bir tasarım ile yazılımın kullanıcıya yansıyacak yönünü aktaran bir ilk örnek üretilir. Prototip kullanıcının kullanımına ve değerlendirilmesine sunulur. Bu değerlendirmelere bakılarak ilk örnek üzerinde gerekli değişiklikler yapılır. Prototipin yeni hali kullanıcı tarafından yeniden değerlendirilir. Böylece kullanıcının istediği yazılıma iyice yaklaşılmış bir ilk örnek üzerinde yazılımın neler yapacağı konusunda kullanıcı ile anlaşmaya varılır. Doğrusal modelin döngüsel versiyonudur. Bu modelde, gereksinim analizi ve prototipleme için tasarım yapıldıktan sonra, geliştirme süreci başlatılır. Prototipleme yaratıldıktan sonra, müşteriye değerlendirme için verilir. Müşteri paketi test eder ve düşüncelerini, ürünü müşterinin tam beklentilerine göre düzenleyen geliştiriciye iletir. Sınırlı sayıdaki yinelemelerden sonra, son yazılım paketi müşteriye verilir. Bu metodolojide, yazılım müşteri ve geliştirici arasında periyodik bilgi gidip gelmeleri sonucunda gelişir.**___
___**Avantajları**___
___***Kullanıcı sistem gereksinimlerini görebilir.**___
___***Karmaş ve yanlış anlaşılmalrı engeller.**___
___***Yeni ve beklenmeyen gereksinimler netleştirilebilir.**___
___***Risk kontrolü spiraldeki gibi sağlanır.**___
___**Dezavantajları**___
___***Belgelendirmesi zor ve yavaştır.**___
___***Prototip hedefleri net değilse hacklenir.**___
___***Düzeltme aşaması atlanırsa, düşük performans verir.**___
___***Müşteri prototipinden de son ürün gibi görünüm bekler.**___
___**Formal Sistem Geliştirme Modeli**___
___**Formal Sistem Geliştirme yazılım tasarım ve gerçekleştirilmesiyle ilgili matematiksel bir tekniktir. Bu modelin temelinde karmaşık sistemleri geliştirme ve program geliştirmeye destek yatar. Formal Sistem Geliştirme Metodu kullanıcı sistemi kullanmaya başladığında karşısına çıkan belirtim hatalarını minimize eder. Formal belirtim, tasarım be geçerleme kullanarak yazılımda doğruluğun geliştirilmesini vurgular. Yazılım artımlarla geliştirilir. Sürekli tümleştirme vardır ve fonksiyonellik tümleştirilen yazılım artımları ile artar. Felsefesi pahalı hata ayıkla işlemini engelleme için ilk kodu yazarken doğru yazmak ver test aşamasından doğruluğunu sağlamaktır.**___
___**Avantajları**___
___***Yazılımdaki belirsizlikleri, eksiklikleri ve uyumsuzlukları saptar.**___
___***Hatasız yazılım geliştirme imkanları sunar.**___
___***Her iterasyondan sonra aşamalı olarak artar efektif çözümler sunar.**___
___***Karmaşık değildir.**___
___**Dezavantajları**___
___***Çok zaman alan ve pahalı bir yöntemdir.**___
___***Kullanımı esnasında teknik olmayan personelle iletişim mekanizması zor işler.**___
___***Sadece birkaç geliştirici bu modelin uygulamasıyla ilgili temel bilgilere sahip olması için yaygın eğitim gerektirir.**___
___**Birleşik Süreç**___
___**Nesneye dayalı yazılım geliştirmek için var olan yöntemlerin deneyimler sonucu kabul gören en iyi özellikleri bir araya getirilerek tümleştirilmiş yazılım geliştirme süreci oluşturulmuştur. Yinelemeli, arttırmalı ve evrimsel aynı zamanda da risk güdümlüdür. Birleşik süreçte yazılım geliştirme aşamaları şu şekildedir:**___
___***Başlangıç: Vizyon kararı, fizibilite çalışması, tamam ya da devam kararı.**___
___***Ayrıntılandırma: Daha gerçekçi çözümleme, çekirdek yapının ve yüksek riskli kısımların yinelemeli olarak oluşturulması.**___
___***Tamamlama: Daha az riskli ve düşük öncelikli kısımların yinelemeli olarak gerçekleşmesi.**___
___***Yayım: Beta testleri, piyasaya sürme çalışmaları.**___
___**Avantajları**___
___***Değişen isteklere uygunluk**___
___***Erken geri besleme**___
___***Büyük sistemlerde çözme kolaylığı**___
___***Her iterasyonda deneyim kazanılması**___
___***Risklerin erken giderilmesi**___
___***Erken ürün elde etme ve takımda moral yükselmesi**___
___**Dezavantajları**___
___***Risk yönetimi zayıftır.**___
___***Dokümantasyon maliyetli olabilir.**___
___***Karmaşıktır.**___
___**Çevik Modeller**___
___**İteratif geliştirme temelli bir grup yazılım geliştirme metodolojisine dayanır. Burada gereksinimler ve çözümler kendinden örgütlü olan farklı grupların ortak çalışmasıyla olgunlaşır. Agile metotları genellikle sık denetim ve adaptasyonun teşvik edildiği disipline edilmiş bir proje yönetim sürecini, takım çalışmasının, kendinden örgütlenmenin ve izlenebilirliğin özendirildiği liderlik felsefesini, kaliteli yazılımların hızlı biçimde geliştirilmesinin hedeflendiği en iyi mühendislik uygulamalarını ve yazılım geliştirme ile müşteri ihtiyaçlarını ve firma amaçlarını yan yana getiren business yaklaşımı destekler.**___
___**Çevik yazılım bir yandan bir değer sistemini, diğer yandan da somut yazılım metotlarını içerir. Çevik yazılıma, yazılım sektöründe yeni bir filozofi akımı, ya da yeni bir yazılım meta modeli olarak bakabiliriz. Bu yeni filozofinin somut örnekleri arasında Extreme Programming, Scrum ve Lean Development bulunmaktadır.**___
___**Değerler:**___
___***Süreç ve araçlar arası etkileşim**___
___***Kapsamlı dokümantasyon üzerinden yazılım geliştirme**___
___***Uzlaşılan taahhüt üzerinden müşteriyle birlikte çalışma**___
___***Değişiklik yönetimini plan üzerinden yönetmek**___
___**Prensipler:**___
___***Teslimatı hızlı ve aralık yaparak müşteri memnuniyeti sağlamak.**___
___***Çalışan yazılımın aylar yerine haftalar süren zamanda teslim etmek.**___
___***Sürecin esas değerlendirme kriteri çalışan sistemdir.**___
___***Gereksinimlere sonradan eklenen değişiklikler mutlaka dikkate alınır.**___
___***Business ve teknik ekip arasında sıkı ve günlük çalışma.**___
___***En iyi iletişim yolu yüz yüze görüşme kabul edilir.**___
___***Proje güvenilir ve motivasyonu yüksek kişiler üzerine kurulur.**___
___***Teknik başarı ve iyi tasarıma düzenli iltifat.**___
___***Basitlik.**___
___***Kendinden örgütlü takımlar.**___
___***Değişen koşullara adaptasyon.**___
___**Avantajları**___
___***İnsanın doğal eğilimine çok yatkındır öğrenim gerektirmez adaptasyon hızlıdır.**___
___***Kısa döngüler dolayısı ile takım elemanlarında motivasyon çok yüksektir. Verim artışı yaşanır.**___
___***Sık çıktı üretip geri besleme aldığından kaynağı müşteri ihtiyaçlarına ve sonuca kanalize etmeye odaklanır.**___
___***Plan aşamasında ayrıntılı plan yerine iterasyonun planı yapılır.**___
___***Değişime açıklık ve esneklik en üst düzeydedir.**___
___***Sürdürülebilir kalite.**___
___***Proje planlama ve yürütme bir arada**___
___***Takım oyunu.**___
___**Dezavantajları**___
___***Kurumsal bir yapıda uygulaması gerçekten zor.**___
___***Dokümantasyon hakkında ki taşları yerinden oynatan yaklaşımı.**___
___***Sürekli değişen ihtiyaçlar dolayısı ile aşırı çalışma.**___
___***Ürünün başarısı = projenin başarısı dolayısı ile kariyer riski**___
___***Takım üzerindeki hedef baskısı.**___
___**Karşılaştırma**___
___**Referanslar**___
___***http://www.slideshare.net/preetimishra14661/process-models-40421019**___
___***Yagup Macit, Eray Tüzün, “Uygulama Yaşam Döngüsü Yönetimi Karşılaştırmalı Süreç İncelemesi”, 9’uncu Ulusal Yazılım Mühendisliği Sempozyumu, 2015**___
___***Ayşe Betül Karagöz, Fatma Molu, “Finans Sektörü Yazılım Süreçlerinde Şelale Modelinden Scrum Modeline Geçiş”, 2nd Internatıonal Symposium On Innovatıve Technologıes In Engıneerıng And Scıence, 2014**___
___***http://www.slideshare.net/MesutGne/software-development-life-cycle-yazlm-gelitirme-yaam-dngs**___
___***https://tr.wikipedia.org/wiki/V-Model_[Yaz%C4%B1l%C4%B1m_geli%C5%9Ftirme)**___
___***http://ceng.gazi.edu.tr/~hkaracan/source/YPY_H3.pdf**___
___***http://slideplayer.biz.tr/slide/2806563/**___
___***http://newton.cs.concordia.ca/~paquet/wiki/images/e/ea/Spiral_model.gif**___
___***http://ecomputernotes.com/software-engineering/formal-methods-model**___
___***Şeyda Ocak, Medine Yıldıztekin, “Güvenli Yazılım Geliştirme Süreç Modellerinin Karşılaştırılması Uygulamaları”, Elektrik-Elektronik Bilgisayar Sempozyumu, 2011**___
___***http://www.robabdul.com/softwaredevelopment/software-development-cycle-for-data-management-system/**___
___***Sanjana Taya, Sheveta Gupta, “Comparative Analysis of Software Development Life Cycle Models”, International Journal of Computer Science and Technology Vol. 2, Issue 4, 2011**___
___***L.Alexander and A. Davis, 1991. “Criteria For Selecting Software Process Models”. In Proceedings of COMPSAC’91 Tokyo, Japan, 09–11–1991 to 09.13.1991, pp. 521–528**___
___**Craig Layman and Victor Basili, “Iterative and Incremental Development: A Brief History”, IEEE Computer, 2003.**___
___**Prateek Sharma, Dhananjaya Singh, “Comparative Study of Various SDLC Models on Different Parameters”, International Journal of Engineering Research, 2015**___
___**Buzluca, F. (2010) Yazılım Modelleme ve Tasarımı ders notları (http://www.buzluca.info/dersler.html)**___
___***https://www.cs.odu.edu/~zeil/cs350/f14/Public/processModels/**___
___**htts//www.isanalizinedir.com/index.php?option=com_content&view=article&id=54:agile&catid=39:yazilim-gelistirme-metodoloji&Itemid=56**___
___**http://www.slideshare.net/okkesemin/agile-proje-ynetimi-10625113**___
___**Amlani,Radhika D., “Analysis and comparative study of various software development process models”, thesis PhD, Saurashtra University, 2013**___
___***Factors Affecting the Choice of Software Life Cycle Models in the Software Industry-An Empirical Study Journal of Computer Science 8 (8): 1253–1262, 2012ISSN 1549–3636 © 2012 Science Publications**___