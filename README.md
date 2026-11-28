# TuyenSinh-RAG-ChatBot

**AI Tư vấn Tuyển sinh & Quy chế Đại học đa lượt** ứng dụng mô hình ngôn ngữ lớn **Qwen2.5-7B (QLoRA)** kết hợp **Hybrid RAG** và trích xuất thông tin `<ie_json>`, hỗ trợ giải đáp chính xác quy chế, thủ tục và tuyển sinh cho 6 trường đại học trong bộ dữ liệu [VixSTORY](https://huggingface.co/datasets/ura-hcmut/VixSTORY).

<p>
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat" alt="Python" />
  <img src="https://img.shields.io/badge/Model-Qwen2.5--7B%20%28QLoRA%29-1F2A8A?style=flat" alt="Model" />
  <img src="https://img.shields.io/badge/Retrieval-Hybrid%20RAG-4C9A2A?style=flat" alt="Retrieval" />
  <img src="https://img.shields.io/badge/UI-Gradio-E05D44?style=flat" alt="UI" />
</p>

---

## Tính năng nổi bật

- Hỗ trợ tra cứu quy chế, thủ tục hành chính và thông tin tuyển sinh của 6 trường đại học (`FTU`, `HCMUS`, `HCMUSSH`, `HCMUT`, `UEH`, `UEL`).
- Tự động xử lý theo luồng rõ ràng: *Nhận diện trường & viết lại truy vấn → Truy xuất Hybrid RAG (ChromaDB + BM25Okapi) → Trích xuất `<ie_json>` → Giải đáp bám sát nguồn*.
- Kết hợp tìm kiếm ngữ nghĩa và từ khóa cùng lớp lọc trường ngoài phạm vi giúp hạn chế tối đa ảo giác số liệu (hallucination).
- Duy trì ngữ cảnh hội thoại đa lượt qua cửa sổ trượt 4 lượt, cho phép thí sinh hỏi nối tiếp tỉnh lược tên trường hoặc so sánh trực tiếp 2 trường.
- Xây dựng trên Gradio với tông màu xanh ngọc tối giản, thân thiện và dễ theo dõi cho học sinh, phụ huynh.
