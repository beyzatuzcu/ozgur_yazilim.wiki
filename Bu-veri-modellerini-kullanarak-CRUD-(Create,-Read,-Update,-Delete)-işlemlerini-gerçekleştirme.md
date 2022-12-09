CRUD işlemleri, veritabanı yönetiminde kullanılan temel işlemlerdir. Bu işlemler, veri tabanında yeni kayıt oluşturma (Create), mevcut kayıtları okuma (Read), mevcut kayıtları güncelleme (Update) ve mevcut kayıtları silme (Delete) gibi işlemleri ifade eder.

Bu veri modellerini kullanarak CRUD işlemlerini gerçekleştirmek için aşağıdaki adımları takip edebilirsiniz:

Veri tabanı bağlantısını oluşturun: Veri tabanına bağlanabilmek için bir JDBC (Java Database Connectivity) bağlantısı oluşturmalısınız. Bu bağlantı sayesinde Java kodunuz ile veri tabanı arasında iletişim kurabilirsiniz.

SQL sorgularını oluşturun: CRUD işlemlerini gerçekleştirmek için SQL sorguları oluşturmanız gerekir. Örneğin, bir rapor kaydını eklemek için INSERT, mevcut rapor kaydını okumak için SELECT, rapor kaydını güncellemek için UPDATE ve rapor kaydını silmek için DELETE gibi SQL sorguları kullanabilirsiniz.

Java kodunuzda SQL sorgularını çalıştırın: JDBC bağlantısı sayesinde Java kodunuzda SQL sorgularını veri tabanına gönderebilir ve sonuçlarını alabilirsiniz. Örneğin, bir rapor kaydı eklemek için aşağıdaki gibi bir kod parçası kullanabilirsiniz:

// Veri tabanı bağlantısı
Connection conn = ...

// Rapor nesnesi
Rapor rapor = ...

// INSERT SQL sorgusu
String sql = "INSERT INTO reports (file_number, patient_name, patient_id, diagnosis_title, diagnosis_details, report_date, photo_paths) VALUES (?, ?, ?, ?, ?, ?, ?)";

// SQL sorgusunu çalıştırmak için bir statement oluşturuyoruz
PreparedStatement stmt = conn.prepareStatement(sql);

// Sorgu parametrelerini dolduruyoruz
stmt.setInt(1, rapor.getFileNumber());
stmt.setString(2, rapor.getPatientName());
stmt.setString(3, rapor.getPatientId());
stmt.setString(4, rapor.getDiagnosisTitle());