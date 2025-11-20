# [INTRODS 2025] Milestone 1 - Crawl arXiv Data

**Course:** Introduction to Data Science (23KHDL2)  
**University:** VNU-HCM University of Science  
**Group:** 12

## 👥 Team Members
| Student ID | Full Name |
|Data|Data|
| 21127324 | Phạm Minh Khôi |
| 21127505 | Ngô Xuân Hiếu |
| 23127119 | Nguyễn Thu Thảo |

## 📺 Demo Video
Xem video demo chi tiết về quá trình chạy tool và kết quả tại đây:  
👉 **[Youtube Link: [INTRODS 2025] Milestone 1 - Nhóm 12](LINK_YOUTUBE_CUA_BAN_O_DAY)**

## 📝 Project Description
Dự án này xây dựng một công cụ thu thập dữ liệu (scraper) từ **arXiv** (bao gồm metadata và full-text LaTeX source) và trích xuất thông tin tham khảo từ **Semantic Scholar API**.

### ⚙️ How it works
Tool hoạt động dựa trên cơ chế bất đồng bộ (Asynchronous) để tối ưu hóa tốc độ:
1.  **Metadata:** Sử dụng `arxiv.py` để lấy metadata và lịch sử phiên bản.
2.  **Full-text:** Sử dụng `aiohttp` để tải song song source file (`.tar.gz`), giải nén và xóa file nén gốc.
3.  **References:** Sử dụng `requests` gọi Semantic Scholar API. Có cơ chế **Rate Limiting** (nghỉ 1.1s sau mỗi request) và tự động retry khi gặp lỗi 429.
4.  **Cleanup:** Tự động xóa các file hình ảnh (figures) không cần thiết, chỉ giữ lại file `.tex` và `.bib` để tiết kiệm dung lượng.
5.  **Concurrency Control:** Sử dụng Semaphore để giới hạn số lượng bài xử lý đồng thời (tránh bị chặn IP).

## 🛠️ Tools & Libraries
* **Python 3.x**
* **Asyncio & Aiohttp:** Quản lý tác vụ bất đồng bộ và tải xuống tốc độ cao.
* **Arxiv:** Tương tác với arXiv API.
* **Requests:** Gọi Semantic Scholar API.
* **Psutil:** Theo dõi RAM sử dụng.
* **Tarfile:** Giải nén source code.

## 📊 Performance & Statistics
Thống kê dựa trên lần chạy thực tế với **1500 bài báo** (sử dụng Semantic Scholar API Key):

| Metric | Value |
|--------|-------|
| **Total Papers Scraped** | 1,500 (Success Rate: 100%) |
| **Total Time** | 10,949.77s (~3 hours) |
| **Avg Time per Paper** | 7.30s |
| **Total Disk Usage** | 1,046.65 MB |
| **Avg Size (Before Cleanup)**| 8 MB/paper |
| **Avg Size (After Cleanup)** | 0.46 MB/paper |
| **Peak RAM Usage** | 469.59 MB |

## 🚀 How to run
1. Clone repository:
   ```bash
   git clone [https://github.com/username/Milestone1_Group12.git](https://github.com/username/Milestone1_Group12.git)