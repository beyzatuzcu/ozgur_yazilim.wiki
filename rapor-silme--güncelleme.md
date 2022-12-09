// Rapor dosyasını okumak için dosya okuma fonksiyonunu kullanın
FileReader fileReader = new FileReader("rapor.txt");
BufferedReader bufferedReader = new BufferedReader(fileReader);

// Okunan dosyadaki her satır için bir döngü oluşturun
String line;
while ((line = bufferedReader.readLine()) != null) {
   // Satırdaki bilgileri parçalayın
   String[] parts = line.split(",");
   
   // İlk parçada kişinin adı, ikinci parçada kişinin yaşı vardır
   String name = parts[0];
   int age = Integer.parseInt(parts[1]);
   
   // Güncellemek istediğiniz kişiyi bulun
   if (name.equals("John")) {
      // Bulunan kişinin yaşını güncelleyin
      age = 30;
   }
   
   // Silmek istediğiniz kişiyi bulun
   if (name.equals("Alice")) {
      // Bulunan kişi için birşey yapmayın, yani kişiyi rapordan çıkarın
      continue;
   }
   
   // Güncellenmiş/silinmiş verileri rapora yazın
   bufferedWriter.write(name + "," + age + "\n");
}

// Dosya okuma ve yazma işlemlerini kapatın
bufferedReader.close();
bufferedWriter.close();