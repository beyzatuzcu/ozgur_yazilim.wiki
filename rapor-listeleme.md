İlk olarak, bir Java projesi oluşturun ve gerekli paketleri ve kütüphaneleri ekleyin.

Raporların tutulduğu bir veritabanına bağlanın ve bu veritabanından raporları okumak için SQL sorguları kullanın.

Raporları okuduktan sonra, bu raporları bir liste olarak ekrana yazdırmak için Java kodunu yazın.

Örnek bir kod parçacığı aşağıdaki gibidir:

// Veritabanı bağlantısı ve SQL sorgularını içeren kod burada yer alacaktır.

// Raporları tutan bir liste oluşturun
List<Rapor> raporlar = new ArrayList<Rapor>();

// Veritabanından raporları okuyun ve listeye ekleyin
while (rs.next()) {
    Rapor rapor = new Rapor();
    rapor.setId(rs.getInt("id"));
    rapor.setBaslik(rs.getString("baslik"));
    rapor.setTarih(rs.getDate("tarih"));
    raporlar.add(rapor);
}

// Raporları listeleyin
for (Rapor rapor : raporlar) {
    System.out.println(rapor.getId() + " - " + rapor.getBaslik() + " - " + rapor.getTarih());
}