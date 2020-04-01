

1. pertama buka cmd, lalu ketik cd tekweeb1800016126 lalu ng serve untuk mengaktifkan localhostnya
<img width="960" alt="1" src="https://user-images.githubusercontent.com/62319376/78142797-96406200-7457-11ea-8c1a-7c4fc692a1bc.png">

2. lalu buka browser ketik localhost:4200
<img width="960" alt="2" src="https://user-images.githubusercontent.com/62319376/78142809-9b9dac80-7457-11ea-8f2e-37381911ca3b.png">

3. lalu buka folder tekweb1800016126 dilocaldisk C lalu src>app>halaman-utama2 menggunakan sublime text. edit sublime text seperti dibawah ini
<img width="960" alt="3" src="https://user-images.githubusercontent.com/62319376/78142814-9d677000-7457-11ea-8f12-394a2fe3e5c8.png">

4. maka tampilan seperti dibawah ini
<img width="960" alt="4" src="https://user-images.githubusercontent.com/62319376/78142820-9e000680-7457-11ea-93b1-0652053db628.png">

5.lalu kita akan membuat folder baru yang bernama pages yang berisi home dan student. caranya adalah buka git bash here lalu ketik ng generate component pages/home. dan ng generate component pages/student
<img width="960" alt="5" src="https://user-images.githubusercontent.com/62319376/78142825-9f313380-7457-11ea-9b43-61716e2cc273.png">

6. maka tampilan seperti dibawah ini untuk folder nya
<img width="960" alt="6" src="https://user-images.githubusercontent.com/62319376/78142827-a0626080-7457-11ea-86d5-addf7cba9f53.png">

7.lalu kita buka file app module.ts menggunakan sublime text dan tambahkan pada kotak yang bewarna merah dibawah ini
<img width="960" alt="7" src="https://user-images.githubusercontent.com/62319376/78142830-a22c2400-7457-11ea-8ed9-2681e1f80638.png">

8.dan tambahkan juga di file app-routing.module.ts menggunakan sublime text yang bewarna kotak merah
<img width="960" alt="8" src="https://user-images.githubusercontent.com/62319376/78142834-a35d5100-7457-11ea-9ae3-5b21ddf9c02f.png">

9. selanjutnya kita ketik localhost:4200/home
<img width="960" alt="9" src="https://user-images.githubusercontent.com/62319376/78142845-a5bfab00-7457-11ea-8b4a-07de036a8100.png">

10. lalu edit pada file halaman-utama2 tambhakan routerLinknya seperti gambar dibawah ini
<img width="960" alt="10" src="https://user-images.githubusercontent.com/62319376/78142855-a6f0d800-7457-11ea-84ff-2a7fd5f84ae6.png">

11.maka kita bisa klik home lalu akan muncul tampilkan untuk halaman rumah
<img width="960" alt="11" src="https://user-images.githubusercontent.com/62319376/78142861-a9533200-7457-11ea-8e94-3e42b267e47b.png">

12.edit atau tambhkan kata kata di file home.component.html sesuka kita
<img width="960" alt="12" src="https://user-images.githubusercontent.com/62319376/78142865-a9ebc880-7457-11ea-985b-53242f483bf1.png">

13.langkah selanjutnya adalah untuk membuat pada folder student , yang sebelum nya adalah home yang berhasil di navigasikan. caranya sama seperti membuat folder home. tambahkan/ketik sesuai pada kotak yang bewarna merah dibawah ini
<img width="960" alt="13" src="https://user-images.githubusercontent.com/62319376/78142870-ab1cf580-7457-11ea-8a93-d2c9a4b39b96.png">

14.lalu ketik localhost:4200/student, maka muncu tulisan student work
<img width="960" alt="14" src="https://user-images.githubusercontent.com/62319376/78142876-ace6b900-7457-11ea-977e-69d9291d7559.png">

15.laluberikan routerLinknya seperti gambar kotak bewarna merah dibawah ini
<img width="960" alt="15" src="https://user-images.githubusercontent.com/62319376/78142880-ae17e600-7457-11ea-8337-daeed255b3f9.png">

16.klik kan pada SISWA makan muncul seperti gambar dibawah ini
<img width="960" alt="16" src="https://user-images.githubusercontent.com/62319376/78142885-afe1a980-7457-11ea-911b-6f051b9b748e.png">

17.lalu kita editkan pada file student.component.html tambhakan kata sesuai kita
<img width="960" alt="17" src="https://user-images.githubusercontent.com/62319376/78142890-b112d680-7457-11ea-8e28-832f66400886.png">

18. klik pada tampilan student nya makan muncul seperti gambar dibawah ini
<img width="960" alt="18" src="https://user-images.githubusercontent.com/62319376/78142894-b2dc9a00-7457-11ea-9cd1-172569a582f8.png">
19. selanjutnya adalah kita tambahkan folder lagi yang bernama teacher di folder pages, sama seperti tadi cara untuk menambhkan foldernya adalah buka git bash nya lalu ketik ng generate component pagse/teacher
<img width="960" alt="19" src="https://user-images.githubusercontent.com/62319376/78142897-b3753080-7457-11ea-9e9c-729cf96c0e67.png">

20. buka file html pada halaman-utama2 lalu edit/tambahkan yang diberikan kotak yang bewarna merah
<img width="960" alt="19a" src="https://user-images.githubusercontent.com/62319376/78142904-b708b780-7457-11ea-8e79-4045678b71f1.png">

21. lalu tambahkan di file app-routing.module.ts menggunakan sublime text seperti gambar dibawah ini
<img width="960" alt="20" src="https://user-images.githubusercontent.com/62319376/78142908-b96b1180-7457-11ea-9eb5-1b6d4f86ca03.png">

22. maka ketik lah dibrowser localhost:4200/teacher
<img width="960" alt="21" src="https://user-images.githubusercontent.com/62319376/78142912-ba9c3e80-7457-11ea-8f13-345f82336ca5.png">

23. lalu tambahkan routerLink nya pada teacher nya
<img width="960" alt="22" src="https://user-images.githubusercontent.com/62319376/78142924-bd972f00-7457-11ea-93f7-1276056e92f5.png">

24.klik pada teacher maka muncul seperti gambar dibawah ini
<img width="960" alt="23" src="https://user-images.githubusercontent.com/62319376/78142927-bec85c00-7457-11ea-818c-0003885786a5.png">

25.edit pada teacher.component.html tambahkan kalimat sesuai yang kita inginkan
<img width="960" alt="24" src="https://user-images.githubusercontent.com/62319376/78142933-bff98900-7457-11ea-8e78-71e38e6e770b.png">

26. maka tampilan seperti gambar dibawah ini
<img width="960" alt="25" src="https://user-images.githubusercontent.com/62319376/78142936-c1c34c80-7457-11ea-89c5-c2f1071543e8.png">

27.lalu tambahkan foto/gambar sesuai keinginan kita. tambahkan pada halaman-utama2 di sublime text seperti dibawah ini. dan ingat, tempatkan file foto di folder assets supaya bisa ditampilkan dan sesuai dengan kodingannya
<img width="960" alt="26" src="https://user-images.githubusercontent.com/62319376/78142942-c25be300-7457-11ea-98f3-4d8ff7bfc311.png">

28. tampilan seperti gambar dibawah ini
<img width="960" alt="27" src="https://user-images.githubusercontent.com/62319376/78142948-c425a680-7457-11ea-88f8-f2ffb42dde79.png">

29. langkah selanjutnya adalah kita akan menginstal bootstrapnya. caranya adalah buka git bash nya lalu ketik npm install --save @ng-bootstrap/ng-bootstrap. tunggu beberapa saat
<img width="960" alt="28" src="https://user-images.githubusercontent.com/62319376/78161251-5eddaf80-746f-11ea-9a28-a2d466d07e38.png">

30. lalu tambahkan di app.module.ts yang bewarna kotak merah menggunakan sublime text
<img width="960" alt="29" src="https://user-images.githubusercontent.com/62319376/78161268-64d39080-746f-11ea-8b32-30cce8279f54.png">

31.selanjutnya adalah kita download file boostrap 4.0 diinternet. jika sudah download ambil file di dist kemudian bootstrap.css copy file tersebut
<img width="960" alt="30" src="https://user-images.githubusercontent.com/62319376/78161277-68671780-746f-11ea-84a6-ebd97ff5c1b2.png">

32.selanjutnya letakkan di file assets pada file bootstrap.css nya
<img width="960" alt="31" src="https://user-images.githubusercontent.com/62319376/78161284-6b620800-746f-11ea-8927-dd15d92b1480.png">

33. lalu edit kan di file style.css menggunakan sublime text ikuti seperti gambar kotak bewarna merah dibawah ini
<img width="960" alt="32" src="https://user-images.githubusercontent.com/62319376/78161290-6d2bcb80-746f-11ea-82dd-38d2b4488d00.png">

34. setelah itu copy kodingan diinternet pada situs getbootsrap dan pilih navbar seperti gambar dibawah ini
<img width="960" alt="33" src="https://user-images.githubusercontent.com/62319376/78161297-6e5cf880-746f-11ea-941f-cd4446fc3b60.png">

35. kemudian paste kan di file halaman-utama2.html menggunakan sublime text
<img width="960" alt="34" src="https://user-images.githubusercontent.com/62319376/78161304-7026bc00-746f-11ea-9bfa-87bbb378a7d7.png">

36. lalu copy kan lg untuk home,student,dan teacher pada html nya. bootsrap yang digunakan adalah jumbotron
<img width="960" alt="35" src="https://user-images.githubusercontent.com/62319376/78161313-7321ac80-746f-11ea-8725-b04d5db7cd2c.png">

37 paste kan pada file home.component.html seperti gambar dibawah ini
<img width="960" alt="36" src="https://user-images.githubusercontent.com/62319376/78161317-7452d980-746f-11ea-94c2-183c5f3f5466.png">

38.pastekan juga pada file student.component.html
<img width="960" alt="37" src="https://user-images.githubusercontent.com/62319376/78161320-761c9d00-746f-11ea-8b1e-ca25b65d5dac.png">

39. pastekan juga pada file teacher.component.html
<img width="960" alt="38" src="https://user-images.githubusercontent.com/62319376/78161321-774dca00-746f-11ea-8a64-defec8fb2e71.png">

40. maka tampilannya seperti ini untuk localhost:4200
<img width="960" alt="39" src="https://user-images.githubusercontent.com/62319376/78161322-79178d80-746f-11ea-95ac-efba6f265f05.png">

41. tampilannya untuk Home atau localhost:4200/home
<img width="960" alt="40" src="https://user-images.githubusercontent.com/62319376/78161325-7a48ba80-746f-11ea-85b0-db537731966b.png">

42. tampilannya untuk Student atau localhost:4200/student
<img width="960" alt="41" src="https://user-images.githubusercontent.com/62319376/78161328-7b79e780-746f-11ea-8161-27cc76ccee5d.png">

43. tampilannya untuk teacher atau localhost:4200/teacher
<img width="960" alt="42" src="https://user-images.githubusercontent.com/62319376/78161338-7cab1480-746f-11ea-9920-8897ffc3beb8.png">


