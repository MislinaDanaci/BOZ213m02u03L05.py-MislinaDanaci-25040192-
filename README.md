# BOZ213m02u03L05: 3.4.9 LAB - Bir Düzlem Üzerindeki Noktalar (Point)

## Amaç
Bu laboratuvar çalışmasında, Nesne Yönelimli Programlama (OOP) ilkelerinden **kapsülleme (encapsulation)** ve Python'ın standart `math` modülündeki `hypot()` fonksiyonu kullanılarak Kartezyen koordinat düzlemindeki noktaları temsil eden ve iki nokta arasındaki Öklid mesafesini hesaplayan `Point` sınıfı geliştirilmiştir.

## Sınıf ve Metot Yapısı

### `Point` (Nokta Sınıfı)
* `__init__(self, x=0.0, y=0.0)`: Varsayılan değerleri `0.0` olan `x` ve `y` koordinatlarını parametre olarak alır ve gizli (`private`) nesne özellikleri (`self.__x`, `self.__y`) olarak saklar.
* `getx(self)`: Noktanın gizli `self.__x` koordinat değerini döndürür.
* `gety(self)`: Noktanın gizli `self.__y` koordinat değerini döndürür.
* `distance_from_xy(self, x, y)`: Nesnenin tuttuğu nokta ile argüman olarak verilen `(x, y)` koordinatları arasındaki mesafeyi `math.hypot()` kullanarak hesaplar ve döndürür.
* `distance_from_point(self, point)`: Parametre olarak verilen başka bir `Point` nesnesinin koordinatlarını `getx()` ve `gety()` metotlarıyla alarak mevcut nokta ile arasındaki mesafeyi hesaplar ve döndürür.

## Çalıştırma ve Beklenen Çıktı
Test kodunda `(0, 0)` ve `(1, 1)` koordinatlarında iki `Point` nesnesi oluşturulur; önce bu iki nokta arasındaki mesafe, ardından `(1, 1)` noktasının `(2, 0)` koordinatına olan uzaklığı hesaplanarak ekranda aşağıdaki çıktı elde edilir:

    1.4142135623730951
    1.4142135623730951
