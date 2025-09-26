# ExpenseIQ - AI-Powered Expense Tracker
## Project Overview
**ExpenseIQ** is a .NET WPF desktop application that leverages artificial intelligence to automate expense tracking and budget management. It demonstrates comprehensive AI implementation in personal finance management, incorporating advanced prompting, structured outputs, RAG, evaluation frameworks, and observability tools in a practical, privacy focused desktop application.

### Core Idea
The application transforms manual expense categorization and budget monitoring into an intelligent, automated process that learns from user behavior and provides personalized financial insights.

### Real-World Problem
Traditional expense tracking suffers from:
- **Time-consuming manual categorization** of every transaction
- **Generic budgeting tools** that don't adapt to individual spending patterns
- **Reactive budget management** that alerts users after overspending occurs
- **Limited actionable insights** for financial improvement
- **Poor user adoption** due to tedious data entry requirements

### Solution
ExpenseIQ addresses these problems through:
- **AI-powered categorization** with 85%+ accuracy
- **Predictive budget alerts** before overspending occurs
- **Personalized recommendations** based on spending patterns
- **OCR receipt scanning** for effortless data entry
- **Privacy-first architecture** with local data storage

## User Workflow

1. **Setup**: Configure income, budgets, and financial goals
2. **Input**: Add expenses via manual entry, receipt scan, or CSV import
3. **AI Processing**: Automatic categorization with confidence scoring
4. **Review**: Correct AI suggestions to improve future accuracy
5. **Insights**: Receive budget alerts and optimization recommendations

## AI Features to Be Implemented

### Prompt Engineering
**Purpose**: Intelligent expense categorization using few shot learning
- **Few shot prompting** with categorization examples for improved accuracy
- **Chain of thought prompting** for budget analysis reasoning
- **Context aware prompts** that adapt to user spending patterns
- **Justification**: Essential for accurate expense categorization from natural language descriptions

### Structured Outputs
**Purpose**: Type-safe, consistent AI responses for financial data
- **JSON schema validation** for expense categorization responses
- **C# record types** with strong typing for financial calculations
- **Confidence scoring** integrated into all AI outputs
- **Justification**: Ensures reliable data processing and seamless integration with .NET application

```csharp
public record ExpenseCategorization(
    string PrimaryCategory,
    decimal ConfidenceScore,
    string Reasoning,
    BudgetImpact Impact
);
```

### Retrieval-Augmented Generation (RAG) and Vector Databases
**Purpose**: Personalized financial advice using user history and knowledge base
- **Local vector storage** using SQLite with vector extensions
- **User spending pattern embeddings** for contextual recommendations
- **Financial knowledge base** with budgeting tips and best practices
- **Semantic search** for relevant advice based on user queries
- **Justification**: Provides personalized, contextual financial advice based on user's unique spending patterns

### Evaluation Frameworks
**Purpose**: Continuous assessment and improvement of AI accuracy
- **Ground truth datasets** for categorization accuracy testing
- **A/B testing framework** comparing different AI models and prompts
- **User feedback loops** collecting corrections and satisfaction ratings
- **Accuracy metrics tracking** over time with performance dashboards
- **Justification**: Ensures AI system maintains and improves accuracy through systematic evaluation

### Observability Tools
**Purpose**: Monitor AI performance and system health
- **Local telemetry** tracking categorization accuracy and response times
- **Performance monitoring** for memory usage and database query optimization
- **Error logging** with structured logging using Serilog
- **User behavior analytics** for feature usage and adoption patterns
- **Justification**: Critical for maintaining system reliability and identifying improvement opportunities

## Technology Stack
- **Frontend**: WPF with MVVM using CommunityToolkit.Mvvm
- **AI**: Semantic Kernel + Azure OpenAI GPT-4
- **Database**: SQLite with Entity Framework Core
- **ML**: ML.NET for local pattern recognition
- **Security**: .NET Data Protection API for local encryption

## Architecture
ExpenseIQ architecture follows a layered approach with AI at its core:
```mermaid
flowchart TD
  A[User Input] -->|Expenses, Receipts| B[AI Orchestrator]
  A -->|Yes| E[Validation]
  B -->|Prompts| C[Semantic Kernel]
  B -->|Yes| F[Vector Store]
  C -->|API Calls| D[AI]
  C -->|Results| G[Confidence Check]
  D -->|JSON| H[Structured Output]
  E -->|Embeddings| F
  E -->|Valid Data| I[Local Datastore]
  F -->|Context| G
  F -->|No| J[Human Review]
  G -->|Yes| H
  G -->|No| K[Guardrails]
  H -->|Processed Data| L[Result Processing]
  L -->|Yes| K
  K -->|Review Needed| J
  K -->|No Review| I
  J -->|Verified Data| I
```
The architecture enables an intelligent data flow where user inputs are processed through AI systems with appropriate validation, confidence checks, and human review when necessary. All data remains locally stored for privacy.

### Data Pipeline
1. **Input**: Multi modal (text, receipt images, CSV)
2. **AI Processing**: Categorization with confidence scoring
3. **Validation**: Guardrails and human in the loop review
4. **Storage**: Local datastore with vector embeddings
5. **Learning**: Continuous model improvement from feedback

## Example Prompts & Expected Outputs
### Sample Prompt 1: Expense Categorization
```
Categorize this expense using examples:

Example: $12.50 at Starbucks, 8:30 AM → Coffee & Beverages (0.95 confidence)
Example: $45.99 at Shell Gas → Transportation (0.89 confidence)

Expense: $89.99 at Best Buy, Saturday 2:30 PM
User patterns: Electronics purchases typically for home office setup

Provide category and confidence score (0-1).
```

**Expected Structured Output:**
```json
{
  "primary_category": "Electronics",
  "confidence_score": 0.87,
  "reasoning": "Best Buy is electronics retailer, weekend timing and user history suggest personal electronics purchase",
  "budget_impact": {
    "remaining_budget": 310.01,
    "percentage_used": 22.5,
    "overage_risk": "low"
  }
}
```

### Sample Prompt 2: Budget Advisory
```
Analyze this user's spending pattern and provide recommendations:

User Profile:
- Monthly income: $4,500
- Dining out budget: $300
- Current dining expenses: $247 (with 8 days left in month)
- Recent pattern: 3 expensive dinners this week

Provide specific, actionable recommendations with reasoning.
```

**Expected Response:**
```json
{
  "risk_assessment": "moderate_overage_risk",
  "recommendations": [
    {
      "action": "Limit dining out to $50 for remaining 8 days",
      "reasoning": "Current trajectory suggests $320+ spend, exceeding budget by $20+",
      "impact": "Stay within budget and maintain savings goals"
    },
    {
      "action": "Consider meal prep for workday lunches",
      "reasoning": "3 expensive dinners this week indicate pattern shift",
      "potential_savings": "$15-20 per day"
    }
  ],
  "confidence_score": 0.91
}
```

## Example Workflow
**Input**: Receipt scan - $127.50 at "Joe's Steakhouse"
**Process**: 
1. OCR extraction (0.94 confidence)
2. AI categorization → "Dining Out" (0.91 confidence)
3. Budget impact → 74% of dining budget used
4. Recommendation → "Reduce dining frequency"
5. Human review → Business expense confirmation

**Result**: Structured expense entry with actionable insights

## Evaluation Strategy
### Effectiveness Assessment Methods
**AI Categorization Accuracy**
- **Ground Truth Dataset**: 1000+ manually verified expense categorizations
- **Target Metrics**: >85% accuracy for high confidence predictions
- **Evaluation Frequency**: Weekly automated testing with performance trend tracking

**User Experience Metrics**
- **Time-to-Value**: Measure reduction in expense tracking time (target: 75% reduction)
- **User Adoption Rate**: Percentage of AI suggestions accepted without modification
- **Error Recovery**: Speed and accuracy of user corrections and learning integration

**Business Impact Evaluation**
- **Budget Adherence**: Track users staying within AI recommended budgets (target: 70%)
- **Goal Achievement**: Success rates for reaching savings and spending objectives
- **Behavioral Change**: Long term spending pattern improvements over 6+ months

**A/B Testing Framework**
- **Model Comparison**: GPT-4 vs GPT-3.5-turbo for different categorization tasks
- **Prompting Strategies**: Few-shot vs zero-shot vs chain-of-thought approaches
- **UI/UX Variations**: Different confidence threshold displays and human-in-loop interfaces

**Continuous Evaluation Pipeline**
```csharp
public async Task<EvaluationReport> RunWeeklyEvaluation()
{
    var accuracyMetrics = await EvaluateCategorizationAccuracy();
    var userSatisfaction = await CollectUserFeedback();
    var businessImpact = await AnalyzeBudgetAdherence();
    
    return new EvaluationReport(accuracyMetrics, userSatisfaction, businessImpact);
}
```

## Observability Plan
### Performance Tracking
**AI Model Performance**
- **Categorization Accuracy**: Real-time tracking with trend analysis
- **Response Times**: Monitor AI service latency and optimize for <500ms responses
- **Token Usage**: Track OpenAI API consumption and cost optimization
- **Confidence Distribution**: Analyze confidence score patterns to improve thresholds

**System Health Monitoring**
- **Memory Usage**: Track application resource consumption and detect memory leaks
- **Database Performance**: SQLite query optimization and connection pool monitoring
- **Error Rates**: Comprehensive error tracking with automatic alerting
- **Crash Reporting**: Automated crash detection with detailed stack traces

**User Behavior Analytics (Privacy-First)**
- **Feature Usage**: Track which AI features are most/least adopted
- **Correction Patterns**: Analyze user corrections to identify AI improvement areas
- **Goal Progress**: Monitor user success rates for financial objectives
- **Session Analytics**: Track user engagement patterns while preserving privacy

**Implementation Stack**
```csharp
public class ObservabilityService
{
    private readonly ILogger<ObservabilityService> _logger;
    
    public async Task TrackCategorizationAccuracy(string category, bool userCorrected)
    {
        var metric = new AccuracyMetric
        {
            Timestamp = DateTime.UtcNow,
            Category = category,
            WasCorrect = !userCorrected
        };
        
        await _localMetricsStore.RecordMetric(metric);
        _logger.LogInformation("Categorization accuracy: {Accuracy}", metric.WasCorrect);
    }
}
```

**Privacy & Data Handling**
- **Local-Only Storage**: All metrics and analytics data stored locally
- **Opt-in Telemetry**: Optional anonymous usage statistics for product improvement
- **Data Retention**: Automatic cleanup of old metrics data to preserve privacy
- **User Control**: Complete user control over data export and deletion

## Implementation Roadmap
### Phase 1: Core Application
- WPF app with MVVM pattern
- SQLite database with Entity Framework
- Basic expense entry and categorization
- Local data encryption

### Phase 2: AI Integration  
- Azure OpenAI integration
- Receipt scanning with OCR
- Intelligent categorization with confidence scoring
- Budget recommendations

### Phase 3: Advanced Features
- CSV import functionality
- Advanced analytics and reporting
- Goal tracking with progress visualization
- Predictive budget alerts

### Phase 4: Polish & Release
- UI refinement and testing
- Performance optimization
- Package creation and distribution

## Success Metrics
- **AI Accuracy**: >85% categorization accuracy
- **User Efficiency**: 75% reduction in expense tracking time  
- **Budget Adherence**: 70% of users stay within AI-recommended budgets
- **Goal Achievement**: Track user success rates for financial objectives