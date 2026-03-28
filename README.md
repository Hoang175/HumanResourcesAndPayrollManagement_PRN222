# 🏢 Human Resources & Payroll Management System

[![.NET](https://img.shields.io/badge/.NET-8.0-512BD4?style=for-the-badge\&logo=dotnet\&logoColor=white)]()
[![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge\&logo=microsoft-sql-server\&logoColor=white)]()
[![EF Core](https://img.shields.io/badge/Entity_Framework_Core-39A9DC?style=for-the-badge\&logo=nuget\&logoColor=white)]()

> 🚀 Hệ thống quản lý **nhân sự - chấm công - tiền lương** toàn diện, xây dựng bằng **.NET 8 + SQL Server**, áp dụng kiến trúc **N-Tier (BLL, DAL)**.

🔗 **Repository:**
👉 [https://github.com/Hoang175/HumanResourcesAndPayrollManagement_PRN222.git](https://github.com/Hoang175/HumanResourcesAndPayrollManagement_PRN222.git)

---

## 🌟 Tổng Quan

Hệ thống mô phỏng quy trình quản lý nhân sự trong doanh nghiệp:

* 👥 Quản lý nhân viên
* ⏱ Chấm công (Attendance)
* 💰 Tính lương (Payroll)
* 📝 Nghỉ phép & phúc lợi
* 🔐 Phân quyền theo vai trò

---

## 🔐 Phân Quyền Người Dùng (Roles)

### 👑 Admin

* Toàn quyền hệ thống
* Quản lý tài khoản & phân quyền
* Quản lý danh mục:

  * 🏢 Phòng ban
  * 🧑‍💼 Chức vụ
  * 💸 Phụ cấp
  * 📄 Hợp đồng

---

### 👥 HR (Nhân sự)

* 📌 Duyệt đơn nghỉ phép
* 💰 Tính lương & xuất bảng lương
* 📂 Quản lý hồ sơ nhân viên
* 📄 Quản lý hợp đồng

---

### 👔 Manager

* ⏳ Quản lý tăng ca (Overtime)
* 👨‍👩‍👧‍👦 Theo dõi nhân sự trong bộ phận
* 📊 Giám sát tình hình làm việc

---

### 👨‍💻 Employee

* ⏱ Check-in / Check-out
* 💵 Xem bảng lương cá nhân
* 📝 Gửi đơn xin nghỉ phép

---

## 🛠 Tech Stack

| Layer           | Công nghệ                                   |
| --------------- | ------------------------------------------- |
| ⚙ Backend       | .NET 8 (ASP.NET Core MVC)                   |
| 🗄 Database     | SQL Server                                  |
| 🔄 ORM          | Entity Framework Core (Code First)          |
| 🏗 Architecture | N-Tier (BLL, DAL)                           |
| 🎨 Frontend     | HTML, CSS, JavaScript, Bootstrap / Tailwind |
| 🔔 UI Alert     | SweetAlert2                                 |

---

## 🚀 Getting Started

### 📥 Clone Repository

```bash
git clone https://github.com/Hoang175/HumanResourcesAndPayrollManagement_PRN222.git
```

---

### 🧱 Migrate Database (EF Core)

Mở **Package Manager Console** và chọn:

👉 `HumanResourcesManager.DAL`

Chạy:

```powershell
Add-Migration InitDatabase
Update-Database
```

---

## 📂 Cấu Trúc Dự Án

```
📁 HumanResourcesManager           → Web UI (Controllers, Views)
📁 HumanResourcesManager.BLL       → Business Logic Layer
📁 HumanResourcesManager.DAL       → Data Access Layer (EF Core)
📁 HumanResourcesManager.Tests     → Unit Tests
```

---

## ❤️ Author

**Hoang175**

> Built with passion & caffeine ☕

---

