# Health Truth Bot - URL Analyzer

## Overview
The URL Analyzer is a powerful tool designed to help users verify the credibility of health-related websites and articles. It analyzes URLs for potential misinformation and provides detailed reports on the trustworthiness of health information sources.

## Features

### 🔍 **Smart URL Analysis**
- **URL Validation**: Automatically validates URL format and protocol
- **Content Analysis**: Analyzes health claims and medical information
- **Credibility Scoring**: Provides a 0-100 credibility score
- **Status Classification**: Categorizes content as verified, questionable, misleading, or false

### 📊 **Detailed Reports**
- **Fact-Check Results**: Individual analysis of health claims with verdicts
- **Source Verification**: Lists verified medical sources and their credibility levels
- **Evidence Summary**: Provides evidence-based explanations for each verdict
- **Analysis Summary**: Comprehensive overview of the content's reliability

### 🚀 **Enhanced User Experience**
- **Real-time Progress**: Shows analysis steps in real-time
- **Loading Skeletons**: Beautiful loading states during analysis
- **Example URLs**: Pre-loaded example URLs for testing
- **Analysis History**: Keeps track of recent analyses
- **Export Functionality**: Export results as JSON files

### 🎯 **Smart Pattern Recognition**
The analyzer uses intelligent pattern matching to categorize URLs:
- **Health/Medical/Clinic URLs**: Higher credibility scores for professional sources
- **Supplement/Cure/Miracle URLs**: Lower scores for questionable claims
- **General Health URLs**: Mixed credibility assessment

## Usage

### 1. **Basic Analysis**
1. Navigate to the URL Analyzer page
2. Enter a health-related URL in the input field
3. Click "Analyze" or press Enter
4. Wait for the analysis to complete
5. Review the detailed results

### 2. **Example URLs**
Use the provided example URLs to test the analyzer:
- `https://mayoclinic.org/health-information` - High credibility
- `https://webmd.com/health-news` - Medium credibility  
- `https://supplement-miracle-cure.com` - Low credibility

### 3. **Understanding Results**

#### **Credibility Score (0-100)**
- **85-100**: Highly credible, evidence-based sources
- **65-84**: Moderately credible with some verification needed
- **28-64**: Questionable or misleading content
- **0-27**: False or dangerous health claims

#### **Status Categories**
- **Verified**: Content is supported by scientific evidence
- **Questionable**: Mixed evidence quality, requires verification
- **Misleading**: Contains false or exaggerated claims
- **False**: Completely unsupported by medical consensus

#### **Claim Verdicts**
- **True**: Supported by reliable evidence
- **False**: Contradicted by medical consensus
- **Unverified**: Insufficient evidence to determine

### 4. **Exporting Results**
- Click "Export Results" button on any analysis
- Results are downloaded as a JSON file
- Includes timestamp, analysis duration, and all findings

### 5. **Analysis History**
- View recent analyses in the "Recent Analyses" section
- Click "View" to reload previous results
- History is limited to the last 5 analyses

## Technical Details

### **Analysis Process**
1. **URL Validation**: Checks format and protocol
2. **Content Fetching**: Simulates webpage content retrieval
3. **Claim Analysis**: Identifies and evaluates health claims
4. **Source Verification**: Checks credibility of referenced sources
5. **Final Assessment**: Generates comprehensive report

### **Response Time**
- Typical analysis: ~2 seconds
- Progress updates every 500ms
- Real-time step-by-step feedback

### **Data Structure**
```typescript
interface AnalysisResult {
  url: string;
  title: string;
  credibilityScore: number;
  status: "verified" | "questionable" | "misleading" | "false";
  claims: Array<{
    text: string;
    verdict: "true" | "false" | "unverified";
    evidence: string;
  }>;
  sources: Array<{
    name: string;
    url: string;
    credibility: "high" | "medium" | "low";
  }>;
  summary: string;
  timestamp: string;
}
```

## Best Practices

### **For Users**
- Always verify critical health information with healthcare professionals
- Use multiple sources to cross-reference information
- Be skeptical of miracle cure claims
- Check author credentials and source citations

### **For Developers**
- The component is fully responsive and accessible
- Toast notifications provide user feedback
- Error handling covers edge cases
- Mock data can be replaced with real API calls

## Future Enhancements

- **Real-time Web Scraping**: Actual content analysis
- **AI-powered Fact Checking**: Machine learning verification
- **Database Integration**: Persistent analysis history
- **API Endpoints**: External health verification services
- **Mobile App**: Native mobile application

## Support

For technical support or feature requests, please refer to the main project documentation or create an issue in the repository.

---

**Note**: This tool is designed for educational and informational purposes. It should not replace professional medical advice or diagnosis.
