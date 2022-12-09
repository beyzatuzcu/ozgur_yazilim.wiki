public class Rapor {
  // Dosya numarası
  private int fileNumber;
  
  // Hasta adı ve soyadı
  private String patientName;
  
  // Hasta kimlik numarası
  private String patientId;
  
  // Tanı başlığı
  private String diagnosisTitle;
  
  // Tanı detayları
  private String diagnosisDetails;
  
  // Raporun verildiği tarih
  private Date reportDate;
  
  // Rapora ait fotoğraf bilgileri
  private List<String> photoPaths;
  
  // Diğer özellikler ve metodlar
}
//Bu sınıfı kullanarak, bir rapor nesnesi oluşturabilir ve bu nesnenin özelliklerini doldurarak rapor bilgilerini saklayabilirsiniz. 
//Örneğin:
// Yeni bir rapor nesnesi oluşturuyoruz
Rapor rapor = new Rapor();

// Raporun özelliklerini dolduruyoruz
rapor.setFileNumber(12345);
rapor.setPatientName("Ahmet Yılmaz");
rapor.setPatientId("123456-78901");
rapor.setDiagnosisTitle("Akut Bronşit");
rapor.setDiagnosisDetails("Hasta akut bronşit nedeniyle tedavi altındadır.");
rapor.setReportDate(new Date());
rapor.setPhotoPaths(Arrays.asList("fotograf1.jpg", "fotograf2.jpg"));

// Rapor bilgilerini ekranda gösteriyoruz
System.out.println("Dosya No: " + rapor.getFileNumber());
System.out.println("Hasta Adı ve Soyadı: " + rapor.getPatientName());
System.out.println("Hasta Kimlik No: " + rapor.getPatientId());
System.out.println("Tanı Başlığı: " + rapor.getDiagnosisTitle());
System.out.println("Tanı Detayları: " + rapor.getDiagnosisDetails());
System.out.println("Rapor Tarihi: " + rapor.getReportDate());
System.out.println("Fotoğraf Bilgileri: " + rapor.getPhotoPaths());
