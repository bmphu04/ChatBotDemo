# 🤖 Chatbot AI với Gemini & Tạo Ảnh

Một ứng dụng chatbot hiện đại được xây dựng bằng Next.js, tích hợp Google Gemini AI và khả năng tạo ảnh từ văn bản.

## ✨ Tính năng

- 💬 **Chat thông minh** với Google Gemini AI
- 🎨 **Tạo ảnh từ văn bản** sử dụng AI
- 🎯 **Giao diện đẹp** và responsive
- ⚡ **Phản hồi real-time** 
- 📱 **Tối ưu mobile**
- 🌟 **Hiệu ứng typing** và loading

## 🚀 Cách sử dụng

### Chat với AI:
- Gõ bất kỳ câu hỏi nào và Gemini AI sẽ trả lời
- AI có thể nhớ ngữ cảnh cuộc hội thoại

### Tạo ảnh:
Sử dụng các cú pháp sau để tạo ảnh:
- \`tạo ảnh [mô tả]\`
- \`vẽ [mô tả]\`
- \`tạo hình [mô tả]\`

**Ví dụ:**
- "tạo ảnh một con mèo dễ thương"
- "vẽ phong cảnh núi non hùng vĩ"
- "tạo hình robot tương lai"

## 🛠️ Công nghệ sử dụng

- **Frontend**: Next.js 15, React 19, TypeScript
- **UI**: Tailwind CSS
- **AI**: Google Gemini Pro
- **Tạo ảnh**: Pollinations.ai API
- **Styling**: Custom CSS với animations

## 📦 Cài đặt

1. Clone repository
2. Cài đặt dependencies:
   \`\`\`bash
   npm install
   \`\`\`

3. Tạo file \`.env.local\` và thêm API key:
   \`\`\`
   NEXT_PUBLIC_GEMINI_API_KEY=your_gemini_api_key_here
   \`\`\`

4. Chạy ứng dụng:
   \`\`\`bash
   npm run dev
   \`\`\`

5. Mở http://localhost:3000

## 🎯 Cấu trúc dự án

\`\`\`
src/
├── app/
│   ├── api/
│   │   ├── chat/route.ts          # API endpoint cho chat
│   │   └── generate-image/route.ts # API endpoint cho tạo ảnh
│   ├── globals.css
│   ├── layout.tsx
│   └── page.tsx
└── components/
    └── ChatBot.tsx                # Component chatbot chính
\`\`\`

## 🔧 API Endpoints

### POST /api/chat
Gửi tin nhắn đến Gemini AI
\`\`\`json
{
  "message": "string",
  "conversationHistory": "Message[]"
}
\`\`\`

### POST /api/generate-image
Tạo ảnh từ mô tả văn bản
\`\`\`json
{
  "prompt": "string"
}
\`\`\`

## 🎨 Giao diện

- **Màu chủ đạo**: Xanh dương (#3B82F6)
- **Nền**: Xám nhạt (#F9FAFB)
- **Tin nhắn người dùng**: Xanh dương với góc bo tròn
- **Tin nhắn AI**: Trắng với viền xám nhẹ
- **Font**: System font stack cho hiệu năng tối ưu

## 🔮 Tính năng mở rộng có thể thêm

- [ ] Dark mode
- [ ] Lưu lịch sử chat
- [ ] Export conversation
- [ ] Voice input/output
- [ ] File upload
- [ ] Multi-language support
- [ ] Custom themes
