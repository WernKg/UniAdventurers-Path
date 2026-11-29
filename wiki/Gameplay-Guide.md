# 🎮 Cẩm Nang Tiên Lộ Tu Hành (76 Nhiệm Vụ & 10 Thành Tựu) — UniTuTien-Path

← [Quay lại Trang chủ Wiki](Home.md) | [Lệnh & Quyền](Commands-and-Permissions.md) | [📚 Cổng Wiki 49 Plugin](https://github.com/WernKg/Uni-TuTienCore/blob/main/wiki/Plugins-Wiki-Index.md)

---

## 1. Quy Tắc Hàng Ngày, Hàng Tuần & Đổi Mới Nhiệm Vụ

- **Nhiệm Vụ Ngày (`/uap` → Daily):** Mỗi ngày phát ngẫu nhiên **`3 nhiệm vụ`** từ kho 20 nhiệm vụ.
- **Đổi Mới Nhiệm Vụ Ngày (Reroll):** Phí **`25,000 Xu/lần`**, mặc định `1 lần/ngày`, tăng theo cảnh giới: .
- **Nhiệm Vụ Tuần:** Phát **`3 nhiệm vụ`** từ kho 15 nhiệm vụ.
- **Nhắc nhận Thành Tựu:** Tự động nhắc mỗi `30 phút` nếu có mốc chưa lĩnh.

---

## 2. 9 NPC Citizens Giao Nhiệm Vụ Chính (`npc_bindings.yml`)

| NPC ID | Tên NPC | Các Nhiệm Vụ Phụ Trách |
| :---: | :--- | :--- |
| NPC #1 | NPC #1 | `chapter_1.chap1_intro`, `chapter_1.chap1_afk` |
| NPC #2 | NPC #2 | `chapter_1.chap1_mine`, `chapter_1.chap1_fish` |
| NPC #3 | ✦ Hoa Thánh — Aurellian | `chapter_1.chap1_mine`, `chapter_1.chap1_fish` |
| NPC #4 | ✦ Tông Sư — Ryxentia | `chapter_2.chap2_gacha`, `chapter_2.chap2_upgrade` |
| NPC #5 | NPC #5 | `chapter_2.chap2_unlock_dungeon`, `chapter_3.chap3_enter`, `chapter_3.chap3_mobs`, `chapter_3.chap3_chest`, `chapter_3.chap3_first_boss` |
| NPC #6 | ✦ Thiên Sư — Organish | `chapter_4.chap4_clear_floors`, `chapter_4.chap4_slayer`, `chapter_4.chap4_legend` |
| NPC #7 | ✦ Thần Vương — Illecius | `chapter_2.chap2_gather` |
| NPC #8 | ✦ Chấp Sự — Windylose | `chapter_1.chap1_intro`, `chapter_1.chap1_afk` |
| NPC #9 | ✦ Chấp Chính — Valerian | `chapter_2.chap2_unlock_dungeon`, `chapter_3.chap3_enter`, `chapter_3.chap3_mobs`, `chapter_3.chap3_chest`, `chapter_3.chap3_first_boss` |

---

## 3. Nhiệm Vụ Chính — 4 Chương (15 Nhiệm Vụ)

| Chương | ID | Tên Nhiệm Vụ | NPC | Yêu Cầu | Phần Thưởng |
| :--- | :--- | :--- | :---: | :--- | :--- |
| ✦ CHƯƠNG 1: Khởi Đầu & Chúc Phúc Hoa Thánh | `chap1_intro` | ✦ Thiên Lộ Khởi Hành | NPC #8 | Online tích lũy 2 phút | [5,000 Xu] \| [2 Ngọc] \| [1 Áo Giáp Da] \| [2 Táo Vàng] |
| ✦ CHƯƠNG 1: Khởi Đầu & Chúc Phúc Hoa Thánh | `chap1_mine` | ⛏ Khai Mạch Địa Tinh | NPC #3 | Đào 15 quặng khoáng sản | [8,000 Xu] \| [2 Ngọc] \| [1 Cúp Sắt] \| [5 Quặng Nham Thạch Cổ] |
| ✦ CHƯƠNG 1: Khởi Đầu & Chúc Phúc Hoa Thánh | `chap1_fish` | 🎣 Thủy Ngư Tụ Linh | NPC #3 | Câu 10 con cá | [10,000 Xu] \| [2 Ngọc] \| [1 Cần Câu Tinh Xảo] \| [10 Mồi Câu Phép Thuật] |
| ✦ CHƯƠNG 1: Khởi Đầu & Chúc Phúc Hoa Thánh | `chap1_afk` | 💤 Tịnh Dưỡng Sinh Khí | NPC #8 | Tích lũy 1 chu kỳ AFK | [20,000 Xu] \| [5 Ngọc] \| [1 Pha Lê Tĩnh Tâm] \| [1 Chìa Rương Ngày] |
| ⛏ CHƯƠNG 2: Tinh Thông Nghề Nghiệp & Mở Khóa Dungeon | `chap2_gacha` | 🎰 Vòng Quay Tinh Tú | NPC #4 | Quay 3 lần Gacha | [15,000 Xu] \| [2 Ngọc] \| [1 Vé Gacha Thường] \| [2 Cỏ Bốn Lá May Mắn] |
| ⛏ CHƯƠNG 2: Tinh Thông Nghề Nghiệp & Mở Khóa Dungeon | `chap2_upgrade` | ⚒ Lửa Rèn Tông Sư | NPC #4 | Cường hóa thành công 3 lần | [25,000 Xu] \| [3 Ngọc] \| [3 Đá Cường Hóa Trung Cấp] \| [1 Bùa Bảo Hộ Cường Hóa] |
| ⛏ CHƯƠNG 2: Tinh Thông Nghề Nghiệp & Mở Khóa Dungeon | `chap2_gather` | ⛏ Khoáng Hạch & Linh Dầu | NPC #7 | Đào 40 quặng khoáng sản + Câu 20 con cá | [35,000 Xu] \| [3 Ngọc] \| [3 Lõi Tinh Luyện Quặng] \| [2 Vảy Cá Vàng Thần] |
| ⛏ CHƯƠNG 2: Tinh Thông Nghề Nghiệp & Mở Khóa Dungeon | `chap2_unlock_dungeon` | 🗝 Chìa Khóa Tháp Vô Cực | NPC #9 | Online tích lũy 5 phút + Cường hóa thành công 5 lần + Hoàn thành 2 chu kỳ AFK | [60,000 Xu] \| [8 Ngọc] \| [3 Chìa Khóa Đồng] \| [2 Chìa Khóa Bạc] \| [2 Chìa Rương Dungeon] \| [Mở Khóa Quyền Vào Infinity Dungeon] |
| ⚔ CHƯƠNG 3: Bước Vào Vực Thẳm (Dungeon) | `chap3_enter` | ⚔ Tiến Vào Tiền Tuyến | NPC #9 | Tiến vào Dungeon 1 lần | [40,000 Xu] \| [4 Ngọc] \| [3 Thuốc Cuồng Nộ Diệt Quái] \| [2 Chìa Khóa Bạc] |
| ⚔ CHƯƠNG 3: Bước Vào Vực Thẳm (Dungeon) | `chap3_mobs` | ⚔ Thanh Trừng Quái Vực | NPC #9 | Giết 50 quái vật trong Dungeon | [60,000 Xu] \| [4 Ngọc] \| [5 Tinh Hoa Quái Hiếm] \| [2 Huyết Tinh Ma Quái] |
| ⚔ CHƯƠNG 3: Bước Vào Vực Thẳm (Dungeon) | `chap3_chest` | 🎁 Thu Hồi Cổ Vật Niêm Phong | NPC #9 | Mở 5 rương báu Dungeon | [80,000 Xu] \| [5 Ngọc] \| [1 Bộ Mở Khóa Vạn Năng] \| [3 Chìa Rương Dungeon] |
| ⚔ CHƯƠNG 3: Bước Vào Vực Thẳm (Dungeon) | `chap3_first_boss` | 👹 Trảm Kẻ Gác Đền Vực Sâu | NPC #9 | Hạ gục 1 Boss Dungeon | [150,000 Xu] \| [12 Ngọc] \| [3 Ngọc Hồn Boss Cổ Đại] \| [1 Chìa Khóa Vàng] \| [2 Vé Gacha Thường] |
| 👑 CHƯƠNG 4: Kẻ Chinh Phục & Twist Bí Mật Hư Không Ma Vương | `chap4_clear_floors` | ⚡ Phục Hồi 5 Tầng Trận Pháp | NPC #6 | Clear và chuyển 5 tầng Dungeon | [180,000 Xu] \| [8 Ngọc] \| [2 Chìa Khóa Vàng] \| [2 Hạch Tâm Hư Không] \| [4 Chìa Rương Dungeon] |
| 👑 CHƯƠNG 4: Kẻ Chinh Phục & Twist Bí Mật Hư Không Ma Vương | `chap4_slayer` | ☠ Trừ Diệt Hộ Pháp Ma Quân | NPC #6 | Giết 200 quái vật Dungeon + Hạ 5 Boss Dungeon | [250,000 Xu] \| [10 Ngọc] \| [1 Trái Tim Quái Chúa] \| [1 Búa Thần Thợ Rèn] \| [1 Vé Gacha Cao] |
| 👑 CHƯƠNG 4: Kẻ Chinh Phục & Twist Bí Mật Hư Không Ma Vương | `chap4_legend` | 👑 Phong Ấn Vĩnh Viễn Ma Vương | NPC #6 | Vượt 15 tầng Dungeon + Hạ 10 Boss Dungeon + Mở 20 rương báu Dungeon | [500,000 Xu] \| [25 Ngọc] \| [1 Huy Hiệu Khai Phá Thần Thoại] \| [2 Chìa Khóa Hoàng Gia] \| [1 Chìa Khóa Thần Thánh] \| [2 Vé Gacha Cao] \| [Danh Hiệu Vua Hầm Ngục] |

---

## 4. Kho 20 Nhiệm Vụ Ngày (`daily.yml`)

| ID | Tên Nhiệm Vụ | Yêu Cầu | Phần Thưởng |
| :--- | :--- | :--- | :--- |
| `daily_kill_mobs_easy` | ⚔ Sát Quái Khởi Động | Giết 30 quái vật | [3,500 Xu] \| [2 Tinh Hoa Quái Thường] \| [1 Chìa Rương Ngày] |
| `daily_kill_mobs_hard` | ⚔ Thảm Sát Hang Quỷ | Giết 75 quái vật | [6,500 Xu] \| [4 Tinh Hoa Quái Thường] \| [1 Chìa Rương Ngày] |
| `daily_mine_ores_easy` | ⛏ Khai Thác Sơ Cấp | Đào 40 khoáng sản | [3,500 Xu] \| [2 Quặng Nham Thạch Cổ] \| [1 Chìa Rương Ngày] |
| `daily_mine_ores_hard` | ⛏ Thợ Mỏ Chuyên Cần | Đào 90 khoáng sản | [6,500 Xu] \| [5 Quặng Nham Thạch Cổ] \| [1 Chìa Rương Ngày] |
| `daily_fish_easy` | 🎣 Thu Hoạch Cá Tươi | Câu 15 con cá | [3,500 Xu] \| [5 Mồi Câu Phép Thuật] \| [1 Chìa Rương Ngày] |
| `daily_fish_hard` | 🎣 Ngư Dân Chăm Chỉ | Câu 35 con cá | [6,500 Xu] \| [10 Mồi Câu Phép Thuật] \| [1 Chìa Rương Ngày] |
| `daily_gacha_rolls` | ✦ Thử Vận Gacha | Quay 5 lượt Gacha | [5,000 Xu] \| [1 Cỏ Bốn Lá May Mắn] \| [1 Chìa Rương Ngày] |
| `daily_gacha_lucky` | ✦ Vận May Chiêu Tài | Quay 10 lượt Gacha | [8,000 Xu] \| [2 Cỏ Bốn Lá May Mắn] \| [1 Chìa Rương Ngày] |
| `daily_afk_zone_short` | ☁ Tịnh Tâm Tu Luyện | Hoàn thành 2 vòng AFK | [3,500 Xu] \| [1 Trà Thanh Tâm] \| [1 Chìa Rương Ngày] |
| `daily_afk_zone_long` | ☁ Thiền Định Thâm Sâu | Hoàn thành 5 vòng AFK | [7,000 Xu] \| [2 Trà Thanh Tâm] \| [1 Chìa Rương Ngày] |
| `daily_dungeon_chest` | 🗝 Săn Tìm Rương Báu | Mở 5 rương Dungeon | [5,500 Xu] \| [2 Chìa Khóa Đồng] \| [1 Chìa Rương Dungeon] |
| `daily_dungeon_boss` | ☠ Trảm Trảm Ma Đầu | Hạ 2 Boss Dungeon | [8,000 Xu] \| [1 Mảnh Lõi Boss] \| [1 Chìa Rương Dungeon] |
| `daily_upgrade_gear` | ⚡ Rèn Đúc Vũ Khí | Cường hóa thành công 3 lần | [6,000 Xu] \| [2 Đá Cường Hóa Sơ Cấp] \| [1 Chìa Rương Ngày] |
| `daily_online_time_30` | ⏰ Tích Cực Hoạt Động | Online 30 phút | [4,000 Xu] \| [1 Thuốc Sinh Lực Thời Gian] \| [1 Chìa Rương Ngày] |
| `daily_online_time_60` | ⏰ Chiến Binh Bền Bỉ | Online 60 phút | [7,500 Xu] \| [2 Thuốc Sinh Lực Thời Gian] \| [1 Chìa Rương Ngày] |
| `daily_combat_combo` | ⚔ Huyết Chiến & Săn Boss | Giết 45 quái vật + Hạ 1 Boss Dungeon | [8,500 Xu] \| [3 Tinh Hoa Quái Thường] \| [1 Chìa Rương Dungeon] |
| `daily_labor_combo` | ⛏ Lao Động & Ngư Phủ | Đào 45 khoáng sản + Câu 20 con cá | [8,000 Xu] \| [3 Quặng Nham Thạch Cổ] \| [1 Chìa Rương Ngày] |
| `daily_dungeon_expert` | 🏰 Chinh Phục Hầm Ngục | Mở 6 rương Dungeon + Hạ 2 Boss Dungeon | [10,000 Xu] \| [3 Chìa Khóa Đồng] \| [1 Chìa Rương Dungeon] |
| `daily_mystic_combo` | ✦ Tu Luyện & Gacha | Hoàn thành 3 vòng AFK + Quay 6 lượt Gacha | [8,500 Xu] \| [2 Trà Thanh Tâm] \| [1 Chìa Rương Ngày] |
| `daily_all_star` | 🌟 Ngôi Sao Ngày Mới | Giết 40 quái vật + Đào 30 khoáng sản + Câu 15 con cá + Online 45 phút | [12,000 Xu] \| [1 Huy Hiệu Mạo Hiểm Đồng] \| [2 Chìa Rương Ngày] |

---

## 5. Kho 15 Nhiệm Vụ Tuần (`weekly.yml`)

| ID | Tên Nhiệm Vụ | Yêu Cầu | Phần Thưởng |
| :--- | :--- | :--- | :--- |
| `weekly_massacre` | ⚔ Đồ Sát Vạn Quỷ | Giết 450 quái vật | [35,000 Xu] \| [2 Tinh Hoa Quái Hiếm] \| [2 Chìa Rương Dungeon] |
| `weekly_boss_slayer` | ☠ Thợ Săn Boss Huyền Thoại | Hạ 25 Boss Dungeon | [50,000 Xu] \| [1 Ngọc Hồn Boss Cổ Đại] \| [3 Chìa Rương Dungeon] \| [1 Vé Gacha Thường] |
| `weekly_ore_quarry` | ⛏ Đại Khai Thác Khoáng Vỉa | Đào 650 khoáng sản | [35,000 Xu] \| [2 Lõi Tinh Luyện Quặng] \| [3 Chìa Rương Ngày] |
| `weekly_ocean_master` | 🎣 Đại Ngư Vương Biển Sâu | Câu 250 con cá | [35,000 Xu] \| [2 Vảy Cá Vàng Thần] \| [3 Chìa Rương Ngày] |
| `weekly_gacha_spree` | ✦ Đại Tiệc Vận May Gacha | Quay 50 lượt Gacha | [45,000 Xu] \| [5 Cỏ Bốn Lá May Mắn] \| [2 Vé Gacha Thường] |
| `weekly_afk_master` | ☁ Bậc Thầy Thiền Định Tu Vi | Hoàn thành 25 vòng AFK | [35,000 Xu] \| [1 Pha Lê Tĩnh Tâm] \| [3 Chìa Rương Ngày] |
| `weekly_treasure_seeker` | 🗝 Khai Mở Kho Báu Cổ | Mở 45 rương Dungeon | [40,000 Xu] \| [2 Chìa Khóa Bạc] \| [2 Chìa Rương Dungeon] |
| `weekly_blacksmith_art` | ⚡ Thợ Rèn Bậc Thầy Thần Binh | Cường hóa thành công 20 lần | [45,000 Xu] \| [2 Đá Cường Hóa Trung Cấp] \| [3 Chìa Rương Ngày] |
| `weekly_time_devotion` | ⏰ Tuần Lễ Cống Hiến | Online 720 phút (~12 giờ) | [40,000 Xu] \| [1 Quả Cầu Tinh Hoa Thời Gian] \| [3 Chìa Rương Ngày] |
| `weekly_dungeon_dominator` | 🏰 Thống Trị Hầm Ngục | Giết 300 quái vật + Hạ 15 Boss Dungeon + Mở 30 rương Dungeon | [55,000 Xu] \| [3 Chìa Khóa Bạc] \| [3 Chìa Rương Dungeon] \| [1 Vé Gacha Thường] |
| `weekly_resource_king` | ⛏ Tài Nguyên Vương Giả | Đào 500 khoáng sản + Câu 200 con cá | [45,000 Xu] \| [2 Lõi Tinh Luyện Quặng] \| [4 Chìa Rương Ngày] |
| `weekly_mystic_cultivator` | ☁ Đạo Sĩ Tu Tiên | Hoàn thành 30 vòng AFK + Quay 40 lượt Gacha + Online 600 phút (~10 giờ) | [50,000 Xu] \| [2 Pha Lê Tĩnh Tâm] \| [1 Vé Gacha Thường] |
| `weekly_forge_and_conquer` | ⚡ Rèn Luyện & Chinh Phạt | Cường hóa thành công 18 lần + Giết 350 quái vật | [48,000 Xu] \| [3 Đá Cường Hóa Trung Cấp] \| [2 Chìa Rương Dungeon] |
| `weekly_grand_all_rounder` | 🌟 Tinh Hoa Toàn Năng | Giết 350 quái vật + Đào 350 khoáng sản + Câu 150 con cá + Hạ 15 Boss Dungeon + Quay 30 lượt Gacha | [65,000 Xu] \| [1 Huy Hiệu Mạo Hiểm Bạc] \| [3 Chìa Rương Dungeon] \| [2 Vé Gacha Thường] |
| `weekly_hero_triumph` | ⚚ Khúc Khải Hoàn Anh Hùng | Online 900 phút (~15 giờ) + Hạ 25 Boss Dungeon + Mở 40 rương Dungeon | [60,000 Xu] \| [1 Chìa Khóa Vàng] \| [3 Chìa Rương Dungeon] \| [2 Vé Gacha Thường] |

---

## 6. 16 Nhiệm Vụ Phụ (`side.yml`) & 8 Nhiệm Vụ Mùa (`seasonal.yml`)

### Nhiệm Vụ Phụ (16)
| ID | Tên Nhiệm Vụ | Yêu Cầu | Phần Thưởng |
| :--- | :--- | :--- | :--- |
| `side_first_blood` | ⚔ Lời Thề Diệt Quỷ | Giết 120 quái vật | [15,000 Xu] \| [6 Tinh Hoa Quái Thường] \| [2 Chìa Rương Ngày] |
| `side_mine_depths` | ⛏ Bí Ẩn Dưới Lòng Đất | Đào 200 khoáng sản | [18,000 Xu] \| [8 Quặng Nham Thạch Cổ] \| [2 Chìa Rương Ngày] |
| `side_legendary_angler` | 🎣 Mồi Câu Cổ Đại | Câu 100 con cá | [16,000 Xu] \| [1 Vảy Cá Vàng Thần] \| [2 Chìa Rương Ngày] |
| `side_dungeon_secrets` | 🏰 Bí Mật Rương Cổ Hầm Ngục | Mở 25 rương Dungeon | [22,000 Xu] \| [1 Chìa Khóa Bạc] \| [2 Chìa Rương Dungeon] |
| `side_boss_conquest` | ☠ Chinh Phục Quái Chúa | Hạ 10 Boss Dungeon | [28,000 Xu] \| [3 Mảnh Lõi Boss] \| [2 Chìa Rương Dungeon] \| [1 Vé Gacha Thường] |
| `side_forge_power` | ⚡ Sức Mạnh Lò Rèn | Cường hóa thành công 12 lần | [25,000 Xu] \| [2 Đá Cường Hóa Trung Cấp] \| [2 Chìa Rương Ngày] |
| `side_peace_mind` | ☁ Tĩnh Lặng Vô Vi | Hoàn thành 15 vòng AFK | [20,000 Xu] \| [1 Pha Lê Tĩnh Tâm] \| [2 Chìa Rương Ngày] |
| `side_destiny_draw` | ✦ Vòng Quay Vận Mệnh | Quay 30 lượt Gacha | [30,000 Xu] \| [3 Cỏ Bốn Lá May Mắn] \| [1 Vé Gacha Thường] |
| `side_explorer_path` | ✎ Dấu Chân Khai Phá | Online 360 phút (6 giờ) | [22,000 Xu] \| [1 Quả Cầu Tinh Hoa Thời Gian] \| [3 Chìa Rương Ngày] |
| `side_dungeon_shadow` | 🏰 Bóng Đêm Dungeon | Giết 250 quái vật + Mở 20 rương Dungeon | [32,000 Xu] \| [2 Chìa Khóa Bạc] \| [2 Chìa Rương Dungeon] |
| `side_deep_sea_mystery` | 🎣 Hải Thần Thử Thách | Câu 180 con cá + Online 180 phút (3 giờ) | [28,000 Xu] \| [1 Ngọc Trai Đại Dương] \| [3 Chìa Rương Ngày] |
| `side_ancient_forge` | ⚡ Bí Kíp Thợ Rèn Hoàng Gia | Đào 150 khoáng sản + Cường hóa thành công 15 lần | [32,000 Xu] \| [1 Bùa Bảo Hộ Cường Hóa] \| [3 Chìa Rương Ngày] |
| `side_abyssal_boss` | ☠ Trảm Diệt Ma Vương Vực Sâu | Giết 200 quái vật + Hạ 18 Boss Dungeon | [40,000 Xu] \| [1 Ngọc Hồn Boss Cổ Đại] \| [3 Chìa Rương Dungeon] \| [1 Vé Gacha Thường] |
| `side_treasure_hoarder` | 🗝 Kẻ Thu Thập Kho Báu | Mở 35 rương Dungeon + Quay 25 lượt Gacha | [35,000 Xu] \| [1 Bộ Mở Khóa Vạn Năng] \| [2 Chìa Rương Dungeon] |
| `side_iron_will` | ⏰ Ý Chí Thép | Hoàn thành 20 vòng AFK + Online 600 phút (10 giờ) | [36,000 Xu] \| [1 Đồng Hồ Cát Gia Tốc] \| [4 Chìa Rương Ngày] |
| `side_ultimate_voyage` | ⚚ Chuyến Hải Trình Vĩ Đại | Câu 250 con cá + Đào 300 khoáng sản + Mở 25 rương Dungeon | [45,000 Xu] \| [1 Huy Hiệu Mạo Hiểm Bạc] \| [3 Chìa Rương Dungeon] \| [2 Vé Gacha Thường] |

### Nhiệm Vụ Mùa (8)
| ID | Tên Nhiệm Vụ | Yêu Cầu | Phần Thưởng |
| :--- | :--- | :--- | :--- |
| `seasonal_dungeon_conqueror` | ⚚ Chinh Phục Toàn Diện Hầm Ngục Mùa | Diệt 120 Boss Dungeon cuối tầng + Mở 250 Rương Kho Báu Dungeon | [150,000 Xu] \| [10 Ngọc] \| [3 Chìa Khóa Vàng Hầm Ngục] \| [3 Ngọc Hồn Boss Cổ Đại] \| [5 Chìa Rương Dungeon] \| [1 Vé Gacha Cao] |
| `seasonal_monster_cataclysm` | ⚔ Thảm Họa Ma Quái (Đại Diệt Quái) | Tiêu diệt 4,500 quái vật | [160,000 Xu] \| [10 Ngọc] \| [2 Trái Tim Quái Chúa] \| [10 Huyết Tinh Ma Quái] \| [5 Chìa Rương Dungeon] \| [5 Vé Gacha Thường] |
| `seasonal_mining_titan` | ⛏ Huyền Thoại Thợ Mỏ Khổng Lồ | Đào 3,500 khoáng sản quý | [150,000 Xu] \| [10 Ngọc] \| [3 Quặng Titanium Thần Thoại] \| [8 Ngọc Hóa Thạch Cổ Đại] \| [10 Chìa Rương Ngày] \| [4 Vé Gacha Thường] |
| `seasonal_ocean_emperor` | 🎣 Hải Hoàng Đế Đại Ngư Trường | Câu 1,500 con cá quý hiếm | [150,000 Xu] \| [10 Ngọc] \| [2 Vật Tổ Hải Vương] \| [8 Ngọc Trai Đại Dương] \| [10 Chìa Rương Ngày] \| [4 Vé Gacha Thường] |
| `seasonal_gacha_celestial` | ⚝ Thiên Vận Chi Thần Gacha | Quay 300 lượt Gacha | [180,000 Xu] \| [15 Ngọc] \| [2 Chìa Khóa Hoàng Gia] \| [15 Cỏ Bốn Lá May Mắn] \| [1 Vé Gacha Cao] |
| `seasonal_supreme_blacksmith` | ⚡ Thần Rèn Vĩ Đại Vượt Thời Gian | Cường hóa thành công 150 lần | [180,000 Xu] \| [15 Ngọc] \| [2 Búa Thần Thợ Rèn] \| [5 Bùa Bảo Hộ Cường Hóa] \| [8 Đá Cường Hóa Cao Cấp] \| [10 Chìa Rương Ngày] \| [1 Vé Gacha Cao] |
| `seasonal_eternal_cultivator` | ☁ Vĩnh Hằng Chân Nhân (AFK & Online) | Hoàn thành 180 vòng AFK + Online 4,500 phút (~75 giờ) | [170,000 Xu] \| [12 Ngọc] \| [2 Đồng Hồ Cát Gia Tốc] \| [10 Pha Lê Tĩnh Tâm] \| [10 Chìa Rương Ngày] \| [5 Vé Gacha Thường] |
| `seasonal_mythic_adventurer` | 🌟 Thần Thoại Khai Phá Vô Tận | Giết 3,000 quái vật + Hạ 100 Boss Dungeon + Mở 200 rương Dungeon + Đào 2,000 khoáng sản + Câu 800 con cá | [250,000 Xu] \| [20 Ngọc] \| [2 Huy Hiệu Khai Phá Thần Thoại] \| [2 Chìa Khóa Hoàng Gia] \| [6 Chìa Rương Dungeon] \| [1 Vé Gacha Cao] |

---

## 7. 10 Thành Tựu Vòng Lặp Vô Hạn (Prestige 21 Mốc/Thành Tựu)

Mỗi thành tựu có **21 mốc**. Hoàn thành mốc 21 sẽ nhận **Thưởng Đại Hoàn Tất (`full-reset-reward`: ~1,500,000 Xu + 20–25 Ngọc + Danh hiệu riêng)** rồi tự động reset sang vòng mới với độ khó nhân theo hệ số vòng!

| ID | Tên Thành Tựu | Loại | Mốc Vòng 1 | Độ Khó Vòng Mới | Thưởng Đại Hoàn Tất (Mốc 21) |
| :--- | :--- | :---: | :--- | :---: | :--- |
| `gacha_master` | ✦ Bậc Thầy Gacha | GACHA_PULL | 21 mốc (10 → 10,500) | ×1.4/vòng (Vô hạn) | [1,500,000 Xu] \| [20 Ngọc] \| [50 Vé Gacha Thường] \| [25 Vé Gacha Cao] \| [10 Vé Gacha Giới Hạn] \| [3 Chìa Hoàng Gia] \| [2 Chìa Thần Thánh] \| [Danh hiệu Vua Gacha] |
| `mob_slayer` | ⚔ Người Diệt Quái | KILL_MOB | 21 mốc (50 → 108,000) | ×1.4/vòng (Vô hạn) | [1,500,000 Xu] \| [20 Ngọc] \| [5 Trái Tim Quái Chúa] \| [25 Huyết Tinh Ma Quái] \| [10 Thuốc Cuồng Nộ Diệt Quái] \| [Danh hiệu Sát Quái] |
| `boss_hunter` | ☠ Thợ Săn Boss | KILL_BOSS | 21 mốc (3 → 3,900) | ×1.4/vòng (Vô hạn) | [1,500,000 Xu] \| [25 Ngọc] \| [5 Vảy Rồng Thần Thoại] \| [12 Hạch Tâm Hư Không] \| [12 Tim Nham Thần] \| [Danh hiệu Thợ Săn Boss] |
| `chest_opener` | 🗝 Mở Rương Kho Báu | CHEST_OPEN | 21 mốc (10 → 15,000) | ×1.4/vòng (Vô hạn) | [1,500,000 Xu] \| [20 Ngọc] \| [3 Chìa Khóa Hoàng Gia] \| [5 Bản Đồ Kho Báu Cổ] \| [10 Bộ Mở Khóa Vạn Năng] \| [Danh hiệu Vua Kho Báu] |
| `upgrade_master` | ⚡ Bậc Thầy Cường Hóa | UPGRADE_SUCCESS | 21 mốc (10 → 7,500) | ×1.4/vòng (Vô hạn) | [1,500,000 Xu] \| [20 Ngọc] \| [6 Búa Thần Thợ Rèn] \| [15 Bùa Bảo Hộ Cường Hóa] \| [25 Đá Cường Hóa Cao Cấp] \| [Danh hiệu Bậc Thầy Cường Hóa] |
| `afk_expert` | ☁ Chuyên Gia AFK | AFK_COMPLETE | 21 mốc (10 → 7,500) | ×1.3/vòng (Vô hạn) | [1,500,000 Xu] \| [20 Ngọc] \| [6 Đồng Hồ Cát Gia Tốc] \| [20 Pha Lê Tĩnh Tâm] \| [Danh hiệu Chuyên Gia AFK] |
| `fisher_king` | 🎣 Vua Ngư Phủ | FISH_CATCH | 21 mốc (25 → 22,500) | ×1.4/vòng (Vô hạn) | [1,500,000 Xu] \| [20 Ngọc] \| [5 Vật Tổ Hải Vương] \| [20 Ngọc Trai Đại Dương] \| [Danh hiệu Vua Câu Cá] |
| `mining_veteran` | ⛏ Đại Thợ Mỏ Kỳ Cựu | MINE_ORE | 21 mốc (80 → 63,000) | ×1.4/vòng (Vô hạn) | [1,500,000 Xu] \| [20 Ngọc] \| [10 Quặng Titanium Thần Thoại] \| [20 Ngọc Hóa Thạch Cổ Đại] \| [Danh hiệu Đại Thợ Mỏ] |
| `time_keeper` | ⏰ Người Gác Thời Gian | ONLINE_TIME | 21 mốc (60 → 58,000) | ×1.2/vòng (Vô hạn) | [1,500,000 Xu] \| [20 Ngọc] \| [15 Mảnh Cát Vĩnh Cửu] \| [25 Quả Cầu Tinh Hoa Thời Gian] \| [Danh hiệu Người Gác Thời Gian] |
| `quest_seeker` | ✎ Nhà Thám Hiểm Chân Chính | QUEST_COMPLETE | 21 mốc (10 → 7,500) | ×1.4/vòng (Vô hạn) | [1,500,000 Xu] \| [20 Ngọc] \| [5 Huy Hiệu Khai Phá Thần Thoại] \| [3 Chìa Khóa Hoàng Gia] \| [Danh hiệu Nhà Thám Hiểm] |

---

## 8. 5 Vật Phẩm Huy Hiệu & La Bàn (`items.yml`)

| ID | Tên Vật Phẩm | Vật Liệu & CMD | Độ Hiếm | Mô Tả |
| :--- | :--- | :--- | :---: | :--- |
| `ADVENTURER_BADGE_BRONZE` | Huy Hiệu Mạo Hiểm Đồng | `PAPER` (`CMD:10397`) | Đặc Biệt | Chứng nhận thám hiểm sơ cấp, dùng thăng cấp bậc Explorer.  • Yêu cầu đạt điều kiện Thám Hiểm Sơ Cấp |
| `ADVENTURER_BADGE_SILVER` | Huy Hiệu Mạo Hiểm Bạc | `PAPER` (`CMD:10396`) | Đặc Biệt | Chứng nhận thám hiểm trung cấp, dùng thăng tiến cấp bậc Vanguard.  • Yêu cầu đạt điều kiện Thám Hiểm Trung Cấp |
| `ADVENTURER_BADGE_GOLD` | Huy Hiệu Mạo Hiểm Vàng | `PAPER` (`CMD:10395`) | Đặc Biệt | Chứng nhận thám hiểm cao cấp, dùng thăng tiến cấp bậc Champion.  • Yêu cầu đạt điều kiện Thám Hiểm Cao Cấp |
| `ADVENTURER_BADGE_MYTHIC` | Huy Hiệu Khai Phá Thần Thoại | `PAPER` (`CMD:10398`) | Đặc Biệt | Chứng nhận thám hiểm tối thượng, dùng thăng tiến cấp bậc Infinite.  • Danh hiệu huyền thoại của Đấng Khai Phá |
| `HERO_COMPASS` | La Bàn Anh Hùng | `COMPASS` | Đặc Biệt | La bàn định vị cổ xưa được ban phước. Quét và hiển thị tọa độ các sự kiện World Boss, Dungeon và Kho Báu.  ᚥ để bắt đầu quét toàn bản đồ |
