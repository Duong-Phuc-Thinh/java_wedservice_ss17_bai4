# Bai 4 - Bao cao xac thuc cho Blockchain Explorer

Trong boi canh Blockchain Explorer phuc vu hang trieu nguoi dung tren web, mobile va nhieu microservices, hai lua chon xac thuc pho bien la Session-based Authentication va JSON Web Token (JWT).

Session-based Authentication co uu diem la quen thuoc, de trien khai trong ung dung web truyen thong va de thu hoi phien dang nhap. Vi session duoc luu o server, he thong co the huy session ngay khi nguoi dung dang xuat, doi mat khau hoac bi khoa tai khoan. Cach nay cung giup giam du lieu nhay cam o client, vi client thuong chi giu session id trong cookie.

Tuy nhien, session co nhieu han che trong he thong phan tan. Moi request can tra cuu session o server hoac kho dung chung nhu Redis, tao them latency va diem nghen khi luong truy cap tang rat lon. Neu co nhieu data center hoac microservices, viec dong bo session, cau hinh sticky session, replication va failover se phuc tap. Session cung kem linh hoat hon cho mobile app va API public, vi no gan nhieu voi cookie va trang thai server.

JWT co uu diem lon ve kha nang mo rong. Token tu chua thong tin can thiet nhu user id, role, thoi gian het han; microservice co the tu xac minh chu ky ma khong can hoi ve authentication server cho moi request. Dieu nay phu hop voi Blockchain Explorer co nhieu dich vu doc lap nhu wallet watchlist, alert service, profile service va mobile API. JWT cung hoat dong tot qua header `Authorization: Bearer`, nen dung duoc nhat quan tren web, mobile va service-to-service.

Nhuoc diem cua JWT la kho thu hoi ngay lap tuc neu chi dung access token stateless. Neu token bi lo, attacker co the dung den khi token het han, vi vay can dat thoi gian song ngan va co refresh token/blacklist khi can. JWT cung de bi lam dung neu dua qua nhieu claims, lam tang kich thuoc request va co nguy co lo thong tin neu luu claims nhay cam. Ngoai ra, quan ly secret key, rotate key va xu ly token het han doi hoi thiet ke can than.

De xuat su dung JWT cho Blockchain Explorer, ket hop access token ngan han, refresh token co luu tru server-side, HTTPS bat buoc, key rotation va co che revoke cho tai khoan bi nghi ngo. Cach nay dap ung tot scalability, cross-device va microservices, trong khi van kiem soat duoc rui ro bao mat bang thoi gian het han ngan va chinh sach thu hoi refresh token.
