# Telegram AI Chatbot - Technical Assessment
## Senior AI & Automation Specialist

## Overview

Build a Telegram-based AI chatbot that analyzes Istanbul attractions data and provides intelligent product recommendations with cross-selling capabilities. This assessment focuses on your ability to create practical AI automation using no-code/low-code tools.

## Data Sources

You will work with two datasets:

- **AI Training Data**: `https://istanbul.com/data/ai.json`
- **Attractions Database**: `https://istanbul.com/data/attractions.json`

These datasets contain information about Istanbul attractions, tours, activities, and related metadata.

## Project Goal

Create a Telegram chatbot that:
1. Engages users in natural conversation
2. Analyzes product data to understand relationships and categories
3. Provides intelligent recommendations based on user interests
4. Suggests cross-selling opportunities (complementary products)
5. Asks clarifying questions to refine suggestions
6. Supports multiple languages

## Core Requirements

### 1. Telegram Bot Integration

- Create and configure a Telegram bot
- Handle incoming messages
- Respond with formatted messages (markdown/HTML)
- Support interactive conversations
- Maintain conversation context

### 2. Product Data Analysis

Your chatbot must demonstrate:

- **Product Understanding**: Parse and analyze the attractions dataset
- **Category Recognition**: Identify product types, themes, locations
- **Cross-Selling Logic**: Suggest complementary products
  - Example: User asks about Galata Tower → Suggest nearby restaurants or Bosphorus cruise
  - Example: User interested in historical sites → Recommend Topkapi Palace + Hagia Sophia combo
- **Smart Filtering**: Consider user preferences, budget, dates, group size

### 3. Conversational AI

- Natural language understanding
- Context-aware responses
- Ask clarifying questions:
  - "How many days will you be in Istanbul?"
  - "What's your budget per person?"
  - "Do you prefer historical sites or modern experiences?"
- Multi-language support (Turkish/English minimum)

## Technical Approach

### Required: n8n Workflow

Build your solution using **n8n** (no-code/low-code automation):

- Use n8n's Telegram node for bot integration
- Implement AI nodes (OpenAI, Claude, or similar)
- Use HTTP Request nodes to fetch JSON data
- Add logic for data analysis and filtering
- Include conversation memory/context management

**Why n8n?**
- Visual workflow builder
- Free self-hosted option
- Built-in AI and Telegram integrations
- Easy to test and iterate

### AI Integration

Use AI for:
- Understanding user intent
- Generating natural responses
- Analyzing product compatibility for cross-selling
- Creating personalized itineraries

Free tier APIs are sufficient:
- OpenAI (GPT-3.5/4)
- Anthropic Claude
- Google Gemini

## Deliverables

### Required:

1. **Working Telegram Bot**
   - Bot username for testing
   - Must be live and responsive

2. **n8n Workflow**
   - Publicly accessible workflow URL (shareable link)
   - JSON export of workflow
   - Must be testable with provided data

3. **Documentation**
   - Setup instructions
   - Environment variables needed
   - Cross-selling logic explanation
   - Example conversation flows
   - Test scenarios

### Bonus:

- Advanced cross-selling algorithms
- User preference learning
- Availability checking
- Booking link generation
- Multi-turn conversation memory
- Proactive suggestions

## Example Conversation Flow

```
User: "Hi, I want to visit Istanbul next week"
Bot: "Welcome! 🇹🇷 How many days will you be staying?"

User: "3 days"
Bot: "Great! Are you interested in historical sites, modern experiences, or both?"

User: "Historical sites"
Bot: "Perfect! I recommend:
🏛️ Hagia Sophia
🕌 Blue Mosque
🏰 Topkapı Palace

Since these are close to each other, you might also enjoy:
🗼 Galata Tower (nearby, great sunset views)
🚤 Bosphorus Cruise (evening option)

Would you like details on any of these?"
```

## Evaluation Criteria

1. **Working Solution** (40%)
   - Bot functionality and reliability
   - Telegram integration quality

2. **Cross-Selling Intelligence** (30%)
   - Product recommendation logic
   - Complementary product suggestions
   - Data analysis approach

3. **User Experience** (20%)
   - Conversation quality
   - Response relevance
   - Multi-language support

4. **Documentation** (10%)
   - Setup clarity
   - Workflow explanation

## Testing Scenarios

Your bot should handle:

- ✅ General inquiries about Istanbul
- ✅ Specific product questions
- ✅ Budget-based filtering
- ✅ Group size considerations
- ✅ Date/availability questions
- ✅ Cross-selling suggestions
- ✅ Multi-language conversations

## Budget Requests

If you need paid tools or premium API access:

- **Deadline**: November 26, 2025 (end of day)
- **Contact**: itsupport@cityberry.com
- **Include**: Tool name, pricing tier, justification

## Submission Deadline

**December 1, 2025**

Submit:
- Telegram bot username
- n8n workflow URL + JSON export
- Documentation

## Support

For questions or clarifications:

**Email**: itsupport@cityberry.com

---

**Note**: This assessment evaluates your AI automation skills and no-code proficiency. Focus on creating a functional, intelligent chatbot that demonstrates practical cross-selling logic and good UX.

Good luck!
