# present-slot-4-prm

## Demo and explain the steps to do exercise 1 lab 3

---

## Step 1: Tạo 1 project mới
<p float="left">
  <img alt="step1" src="https://github.com/user-attachments/assets/574cffa1-887e-4453-a375-be9fd148e413" width="47%" />
  <img alt="step1_2" src="https://github.com/user-attachments/assets/6ca6a0dc-fe1a-41fc-993d-8b4012488c1b" width="47%" />
</p>

---

## Step 2: Thêm **ListView** vào layout `activity_main.xml`
<p float="left">
  <img src="https://github.com/user-attachments/assets/aecf038d-2f01-497f-8a15-c6ae3138492f" width="47%" />
  <img src="https://github.com/user-attachments/assets/cc49a488-7942-4df9-9fb6-eda306b8dcf8" width="47%" />
</p>

---

## Step 3: Khai báo **ListView** và thêm dữ liệu trong `MainActivity.java`
<p float="left">
  <img alt="step3" src="https://github.com/user-attachments/assets/51449b62-2d20-49b0-ae25-9f3fc19b8352" width="47%" />
  <img alt="step3_2" src="https://github.com/user-attachments/assets/22001691-f32a-4a1d-847b-61e310415683" width="47%"/>
</p>

---

## Step 4: Thêm chức năng nhập và xử lý

### 4.1 Layout: thêm **EditText** và các Button *Add, Update, Delete*
<p float="left">
  <img alt="step4" src="https://github.com/user-attachments/assets/d765d749-932a-4716-88d9-a961535c169e" width="47%" />
  <img alt="step4_2" src="https://github.com/user-attachments/assets/1543f572-b439-4ee0-962a-bde60942da2b" width="47%" />
</p>
<p float="left">
  <img alt="step4_3" src="https://github.com/user-attachments/assets/a61fe4af-f266-4086-9d69-45a9e70e9363" width="47%" />
  <img alt="step4_4" src="https://github.com/user-attachments/assets/6276b1a5-d544-4692-b95d-ed3abd79ae0f" width="47%" />
</p>

### 4.2 Code: xử lý trong `MainActivity.java`
- Khai báo **index** toàn cục để phục vụ Update/Delete  
- Khai báo **EditText** để nhận input  
- Bắt sự kiện khi click item trong ListView  
- Xử lý Add / Update / Delete  

<p float="left">
  <img alt="step4_5" src="https://github.com/user-attachments/assets/9c11eeb5-23c0-49a3-9b02-f05595c2aa26" width="47%" />
  <img alt="step4_5_2" src="https://github.com/user-attachments/assets/296d713e-b84f-4a19-822d-73f6482ade88" width="47%"/>
</p>
<p float="left">
  <img alt="step4_5_3" src="https://github.com/user-attachments/assets/f803fbd5-e336-4a65-a2f9-6ec54f698a5c" width="47%"/>
  <img alt="step4_5_4" src="https://github.com/user-attachments/assets/79bebbf1-47d7-4a69-9392-356ede7a769c" width="47%"/>
</p>
<p float="left">
  <img alt="step4_8" src="https://github.com/user-attachments/assets/ebd7f9ca-88af-4d9b-807a-af51bf4fe649" width="47%"/>
</p>

---

## Step 5: Test các chức năng

### 5.1 Add function
- Nhập input vào EditText  
- Bấm **Add** → thấy item mới trong ListView  

<p float="left">
  <img alt="step5" src="https://github.com/user-attachments/assets/d2561030-e28d-4d63-a38b-c6d005112210" width="47%" />
  <img alt="step5_2" src="https://github.com/user-attachments/assets/44102045-6ce3-44f8-ae7c-bc7c3894cce8" width="47%" />
</p>
<p float="left">
  <img alt="step5_2_1" src="https://github.com/user-attachments/assets/94102077-c46b-4ee6-93ed-be86ebb13487" width="47%"/>
</p>

---

### 5.2 Delete function
- Chọn item muốn xoá  
- Bấm **Delete** → item biến mất khỏi ListView  

<p float="left">
  <img alt="step5_3" src="https://github.com/user-attachments/assets/cbb656f1-6d5c-4c9c-833f-3ca7e87ffe9d" width="47%"/>
  <img alt="step5_3_2" src="https://github.com/user-attachments/assets/bfdca5fd-ba55-473a-88f7-d2b77a439d20" width="47%"/>
</p>
<p float="left">
  <img alt="step5_3_3" src="https://github.com/user-attachments/assets/1f19ec43-6fb7-40b3-a0f3-d01d1307df4e" width="47%"/>
</p>

---

### 5.3 Update function
- Chọn item muốn sửa  
- Thay đổi nội dung trong EditText  
- Bấm **Update** → item được cập nhật nội dung  

<p float="left">
  <img alt="step5_4" src="https://github.com/user-attachments/assets/48cd9536-40b4-4ba8-a01d-59ba0a043b54" width="47%" />
  <img alt="step5_4_2" src="https://github.com/user-attachments/assets/d0b6ae84-30b5-4f14-b44e-06a52d16f18d" width="47%" />
</p>
<p float="left">
  <img alt="step5_4_3" src="https://github.com/user-attachments/assets/f4730237-b752-4c07-80b7-20b3995f6c08" width="47%"/>
  <img alt="step5_4_4" src="https://github.com/user-attachments/assets/c450cc01-3334-4d00-a251-79a66261978a" width="47%"/>
</p>
