# Individual Report: Lab 3 - Chatbot vs ReAct Agent

- **Student Name**: Trịnh Xuân Đạt
- **Student ID**: 2A202600326
- **Date**: 06/04/2026

---

## I. Technical Contribution (15 Points)

*Describe your specific contribution to the codebase (e.g., implemented a specific tool, fixed the parser, etc.).*

- **Modules Implementated**: CalculateGradePenalty (tính điểm bị trừ do nộp trễ) ở src\tools\teaching_assistant_tools.py
- **Code Highlights**: 
  ```python
  class CalculateGradePenalty(BaseTool):
      """Tool tính điểm bị trừ do nộp trễ"""
      
      def __init__(self):
          super().__init__(
              name="calculate_grade_penalty",
              description="Tính điểm bị trừ do nộp bài muộn. Nhập original_score (0-100) và days_late (số ngày trễ). Trả về điểm cuối cùng và lý do."
          )
          self.penalty_rules = self._load_penalty_rules()
      
      def execute(self, original_score: int = 0, days_late: int = 0) -> str:
          # Logic tính toán penalty dựa trên số ngày trễ
          if days_late == 0:
              penalty_percentage = 0
              explanation = "Nộp đúng hạn"
          elif days_late == 1:
              penalty_percentage = 10
              explanation = "Nộp trễ 1 ngày: trừ 10%"
          elif 2 <= days_late <= 3:
              penalty_percentage = 20
              explanation = "Nộp trễ 2-3 ngày: trừ 20%"
          else:  # > 3 days
              penalty_percentage = 100
              explanation = "Nộp trễ >3 ngày: 0 điểm"
          
          final_score = original_score * (100 - penalty_percentage) / 100
          return json.dumps({
              "success": True,
              "original_score": original_score,
              "days_late": days_late,
              "penalty_percentage": penalty_percentage,
              "final_score": round(final_score, 1),
              "explanation": explanation
          }, ensure_ascii=False)
  ```
- **Documentation**: Tool CalculateGradePenalty được tích hợp vào ReAct loop để xử lý các truy vấn liên quan đến tính điểm bị trừ do nộp trễ. Khi agent nhận được câu hỏi về điểm số và thời gian nộp bài, nó sẽ sử dụng tool này để tính toán chính xác dựa trên quy tắc từ file quy_dinh_mon_hoc.json. Tool trả về kết quả dưới dạng JSON, giúp agent đưa ra câu trả lời chính xác và có lý do rõ ràng.

---

## II. Debugging Case Study (10 Points)

*Analyze a specific failure event you encountered during the lab using the logging system.*

- **Problem Description**: Agent v1 bị mắc kẹt trong vòng lặp parse errors khi xử lý câu hỏi "Làm thế nào để tôi tránh buffer overflow khi dùng strings?", đạt đến max steps (10) mà không đưa ra final answer.
- **Log Source**: Từ file logs/comprehensive_test_20260406_162056.json, scenario_id 3 cho agent_v1. Trace cho thấy 10 steps liên tiếp đều là PARSE_ERROR với content "No valid action found in LLM response".
- **Diagnosis**: Nguyên nhân chính là LLM (GPT-4o) không output đúng format JSON cho action như yêu cầu trong prompt. Có thể do prompt không đủ rõ ràng về format JSON, hoặc model bị confuse khi suy nghĩ về tool phù hợp cho chủ đề buffer overflow. Đây là vấn đề về tool specification và prompt engineering, không phải model kém.
- **Solution**: Cải tiến prompt trong agent_v2 với hướng dẫn rõ ràng hơn về format JSON (chỉ raw JSON, không markdown), thêm retry logic khi parse fail, và giảm max_steps xuống 5 để tránh waste resources. Điều này giúp agent hoạt động ổn định hơn.

---

## III. Personal Insights: Chatbot vs ReAct (10 Points)

*Reflect on the reasoning capability difference.*

1.  **Reasoning**: Thought block trong ReAct loop giúp agent suy nghĩ có cấu trúc trước khi hành động, cho phép multi-step reasoning và sử dụng tools để thu thập thông tin. Ví dụ, agent có thể search_learning_material rồi create_code_example để đưa ra câu trả lời toàn diện. Ngược lại, chatbot baseline chỉ trả lời trực tiếp dựa trên knowledge của model, không thể truy cập external data hoặc thực hiện tính toán chính xác như calculate_grade_penalty.
2.  **Reliability**: Agent đôi khi hoạt động kém hơn chatbot, đặc biệt khi LLM fail to parse action đúng format (như trong debugging case ở trên), dẫn đến stuck loop. Chatbot ít nhất luôn đưa ra câu trả lời, dù có thể sai hoặc generic. Tuy nhiên, agent reliable hơn cho tasks cần accuracy cao như tính điểm penalty.
3.  **Observation**: Environment feedback từ tool observations giúp agent điều chỉnh reasoning tiếp theo. Ví dụ, nếu tool trả về error (như "keyword not found"), agent có thể thử tool khác hoặc reformulate query. Điều này tạo ra adaptive behavior, trong khi chatbot không có feedback loop.

---

## IV. Future Improvements (5 Points)

*How would you scale this for a production-level AI agent system?*

- **Scalability**: Sử dụng asynchronous queue (như Celery hoặc Redis Queue) để xử lý tool calls song song, tránh block khi có nhiều tools chạy đồng thời. Triển khai distributed agents trên multiple servers với load balancing để handle high traffic từ sinh viên. Implement caching layer cho tool results để giảm redundant calls.
- **Safety**: Thêm 'Supervisor' LLM để audit và validate agent actions trước khi execute, đặc biệt cho sensitive operations như grade calculations. Implement input sanitization và rate limiting để prevent abuse. Thêm human-in-the-loop approval cho critical decisions như policy changes.
- **Performance**: Sử dụng Vector DB (như Pinecone hoặc FAISS) để semantic search và tool retrieval trong hệ thống nhiều tools, thay vì linear search. Optimize prompts với few-shot examples và fine-tune model trên teaching assistant domain. Implement response caching và model distillation để reduce latency.

---

link repo nhóm: https://github.com/m1nhb1ee/lab03.C401-C3/tree/main
