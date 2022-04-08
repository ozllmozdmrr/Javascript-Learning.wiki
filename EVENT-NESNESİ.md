# JAVASCRİPT **EVENT** NESNESİ 

Olay (event) arabirimi , Dom'da gerçekleşen herhangi bir olayı temsil eder. Bazıları kullanıcı tarafından üretilen ( mouse veya klavye etkinlikleri gibi ) diğerleri ise API'lar tarafından üretilir. Birçok olay türü vardır, buınların bazıları ana Olay arayüzüne dayalı diğer arayüzleri kullanır.Olayın kendisi , tüm olaylarda ortak özellikleri ve methodları içerir.

  Event : Bir olay nesnesi oluşturur.

  event.type :Tetiklendiğinde, olay türünün adını döndürür.

  event.currentTarget :Olay dinleyicileri olayı tetikleyen öğe döndürür.
   
  event.target:Olayı tetikleyen öğe döndürür.

  button :salt okunur özelliği, olayı tetiklemek için hangi mouse düğmesine basıldığını 
  gösterir.
   
  buttons:salt okunur özelliği, olay tetiklendiğinde hangi düğmelerin mouse üzerinde (veya 
  başka bir giriş cihazında) basıldığını gösterir.
   
  event.timeStamp:Olayın ne zaman olduğunu belirten zamanı gösterir.
  
  event.clientX:Mouse olayı tetiklendiğinde geçerli pencereye göre mouse işaretçisinin 
  yatay koordinatını döndürür.
 
  event.clientY:Mouse olayı tetiklendiğinde geçerli pencereye göre mouse işaretçisinin 
  dikey koordinatını döndürür.
  
  event.pageX:Mouse olayı tetiklendiğinde, belgeye göre mouse işaretçisinin yatay 
  koordinatını döndürür.

  event.pageY :Mouse olayı tetiklendiğinde, belgeye göre mouse işaretçisinin dikey 
  koordinatını döndürür.

  altKey :Bir anahtar olayı tetiklendiğinde "ALT" anahtarının basılı olup olmadığını 
  döndürür.

  ctrlKey :Bir anahtar olayı tetiklendiğinde "CTRL" anahtarının basılı olup olmadığını 
  döndürür.

  shiftKey :Bir anahtar olayı tetiklendiğinde "SHIFT" tuşuna basılı olup olmadığını 
  döndürür.



*** METHODLAR

 stopPropagation () :Dom ile birlikte olayların yayılmasını durdurur.

 preventDefault() : Olayı iptal eder.



























