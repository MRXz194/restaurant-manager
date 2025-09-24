## QuanLyNhaHang – Restaurant Management Application (Windows Forms, .NET Framework 4.8)

A desktop application that supports restaurant operations: role-based login, employee management, table booking, menu, invoices, and reports.
This project was built with Windows Forms (.NET Framework 4.8) for practice purposes.

### Main features
- Role-based login: Manager, Shift Leader, Staff (UI elements enabled/disabled by role)
- Employee management: open the `NhanVien` form to manage staff
- Table booking: open the `DatBan` form to manage tables/reservations
- Menu management: open the `ThucDon` form to add/update/remove items
- Invoice management: open the `HoaDon` form to create and save invoices
- Reporting: open the `ThongKe` form to view reports
- Notes and UI utilities (clock, date, wallpapers, etc.)
- Forgot password / send code: `sendcode` (Twilio integration) and `Forgot_Password`

### dependencies
- .NET Framework 4.8, Windows Forms
- Newtonsoft.Json 13.0.1
- Microsoft.IdentityModel.* 1.1.2 / 5.1.2, System.IdentityModel.Tokens.Jwt 5.1.2
- Twilio 6.14.0 (for OTP via SMS/email if configured)
- Bunifu UI v1.5.3 (UI library – you must provide the DLL)
- SQL Server 
See `QuanLyNhaHang/QuanLyNhaHang.csproj` and the `packages/` folder for details.

### Project structure 
```
QuanLyNhaHang.sln
QuanLyNhaHang/
  App.config
  Program.cs                  // Entry point: starts the `Manhinhcho` form
  KetNoi.cs                   // Database connection helper (SQL Server)
  Dangnhap(.Designer).cs      // Login, choose role from `LoaiChucVu`
  HeThong(.Designer).cs       // Main screen, module navigation
  NhanVien(.Designer).cs      // Employee management
  DatBan(.Designer).cs        // Table booking management
  ThucDon(.Designer).cs       // Menu management
  HoaDon(.Designer).cs        // Invoice management
  ThongKe(.Designer).cs       // Reporting
  sendcode/Forgot_Password    // Forgot password, send code
  Resources/                  // Images, icons
  Properties/                 // Assembly config, resources
```

### code notes
- Current login builds SQL by string concatenation → SQL Injection risk. Use `SqlParameter` or an ORM (Entity Framework/Dapper).
- Passwords appear to be stored in plain text. Hash with salt (bcrypt/Argon2) instead.
- Extract sensitive config (connection strings, Twilio keys) to config files or environment variables.
- Add tests and logging to improve reliability.

### fixxxxxx
- Missing `Bunifu_UI_v1.5.3.dll`: re-add the Reference to a valid DLL path.
- Cannot connect to DB: verify the connection string in `KetNoi.cs`, SQL Server permissions, and service status.
- NuGet issues: clear `packages/` and restore, or run `Update-Package -Reinstall`.



