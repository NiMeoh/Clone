# Nguyên's completed integration — Cinema Management System

This folder is based on the group's `RapPhim-master(1).zip` snapshot. The solution file and both project paths are retained from that archive.

## Integrated work

- Rebuilt `RapPhim/Form1.cs` as the Cinema Dark navigation dashboard (`#121214`, `#E11D48`) with English labels, signed-in employee name/role, module cards and sign-out/re-login flow.
- Manager-only cards are hidden for staff and the click handler checks `PhienDangNhap.YeuCauQuanLy` again. Statistics also checks the role itself.
- Added `FormThongKe.cs`: date range, KPI cards, daily revenue column chart, movie revenue pie chart, and a ranked breakdown grid.
- Added `IThongKeRepository`, `SqlThongKeRepository`, `JsonThongKeRepository`, models and `ThongKeService`; wired the repository factory into `CauHinhLuuTru`.
- SQL revenue by invoice/day is aggregated once per invoice before summing `HoaDon.TongTien`, avoiding the classic invoice-total-times-ticket-count overcount. Movie revenue uses `SUM(Ve.GiaVe)` per movie.
- Demo JSON statistics read the existing `banve.json`; movie breakdown resolves `MaLichChieu` through the existing local schedule/movie catalog. The personal chart control was reused rather than replaced with a package dependency.
- Added `RapPhim.Tests/ThongKeTests.cs` for date filtering, sold-ticket filtering and invoice-total aggregation.
- Updated the demo staff login to `staff1 / 123456`, with demo employee IDs 1 (admin) and 2 (staff1), matching the SQL seed identities.
- Translated visible ticket-sales labels to English while retaining Vietnamese database values for comparisons (`Trống`, `Đôi`, etc.). Invoice display uses the signed-in employee's name when it matches the invoice employee ID.
- Added `#nullable enable` to the two Designer files identified in the progress report.
- Corrected the JSON sample schedule seed from 25 to 3 sold tickets to match the three SQL sample tickets.

## Demo accounts

When no SQL connection is configured:
- Manager: `admin` / `admin123`
- Staff: `staff1` / `123456`

With SQL configured, authentication uses the `NhanVien` table instead.

## Statistics semantics and known limitations

- The team's current schema has no explicit invoice payment-status/cancelled-invoice column. This implementation counts invoices that have at least one ticket with `Ve.TrangThai = N'Đã bán'`; it excludes cancelled ticket rows. If the team later adds a payment/invoice status column, the repository should filter on that authoritative status too.
- Daily/overall revenue uses `HoaDon.TongTien` once per invoice. Movie revenue uses the sum of sold ticket prices (`Ve.GiaVe`) per movie, so invoice totals are not duplicated across multiple ticket rows.
- The JSON ticket-sales file does not contain a movie ID directly. Movie breakdown is available only when its showtime IDs can be resolved from the app's local schedule/movie catalog. SQL mode uses the relational joins and is authoritative.
- Staff/shift-level reporting is not included because the current database schema does not store a shift identifier or cashier shift boundaries.

## Validation status

The archive was structurally inspected and edited, but this execution environment has no `dotnet`, `msbuild`, or `csc` executable. Therefore no build or test result is claimed. Run `dotnet build RapPhim.slnx` and `dotnet test RapPhim.slnx` on Windows with the .NET 10 SDK before merging. Existing team tests unrelated to Nguyên's modules may still include the three database-isolation failures described in the group's 03/12/2026 progress report.

## Files intentionally not changed

- `RapPhim.slnx` is kept exactly from the group master snapshot.
- Other members' SQL schema, ticket payment workflow, showtime logic and management forms were preserved except the small integration fixes listed above.
- No Git commit, branch deletion, merge or push was performed.
