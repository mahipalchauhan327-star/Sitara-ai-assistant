# सितारा AI Assistant

सितारा एक हिंदी-प्रथम वेब AI सहायक है। इसमें AI चैट, बातचीत की स्थानीय हिस्ट्री, हिंदी वॉइस इनपुट, जवाब सुनना, जवाब कॉपी करना, कस्टम व्यक्तित्व निर्देश और मोबाइल-अनुकूल इंटरफ़ेस शामिल हैं।

## चलाने का तरीका

आवश्यकता: Node.js 18 या नया।

1. Repository को clone/download करें और उसके फ़ोल्डर में जाएँ।
2. अपनी API key को environment variable में सेट करें। इसे HTML, JavaScript या GitHub पर कभी न डालें।
3. टर्मिनल में चलाएँ:

   Linux/macOS:
   ```bash
   export OPENAI_API_KEY="अपनी_API_key"
   npm start
   ```

   Windows PowerShell:
   ```powershell
   $env:OPENAI_API_KEY="अपनी_API_key"
   npm start
   ```

4. ब्राउज़र में `http://127.0.0.1:3000` खोलें। वॉइस इनपुट के लिए Chrome/Edge में माइक्रोफ़ोन की अनुमति दें।

`OPENAI_MODEL` से मॉडल बदला जा सकता है। OpenAI-compatible API के लिए `OPENAI_BASE_URL` भी सेट किया जा सकता है। API उपयोग के लिए provider की key और बिलिंग आवश्यक हो सकती है।

## GitHub Pages और सुरक्षा

GitHub Pages केवल static HTML दिखाता है और इस परियोजना का `/api/chat` server नहीं चला सकता। AI replies के लिए Node server को अपनी मशीन या सुरक्षित backend hosting पर चलाएँ। सार्वजनिक hosting पर deploy करने से पहले authentication, rate limiting और HTTPS जोड़ें। बिना सुरक्षा के public API endpoint न बनाएँ।

## गोपनीयता

बातचीत और पसंद इसी browser के `localStorage` में सेव होते हैं। AI से पूछे गए संदेश आपके configured AI provider को भेजे जाते हैं। संवेदनशील जानकारी न भेजें।
