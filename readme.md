# 📊 Banking Risk & Portfolio Analytics Dashboard

## 🎯 Project
A comprehensive banking risk analysis combining Python data science with Power BI visualization. This project analyzes customer portfolios, identifies liquidity vulnerabilities, and provides actionable risk management insights through interactive dashboards and stress testing scenarios.

## 🔍 Project Overview
- **Loan-to-Deposit Ratio Analysis**: Assess lending strategy and liquidity position
- **Portfolio Risk Assessment**: Identify concentration risks and diversification opportunities  
- **Customer Behavior Analysis**: Profile demographics, product usage, and risk patterns
- **Stress Testing**: Simulate loan defaults and deposit withdrawal scenarios
- **Interactive Dashboards**: Real-time KPI monitoring and drill-down capabilities

## 🖼️ Dashboard Preview
![Summary Dashboard](images/Summary.jpg)
![Risk Overview Dashboard](images/Risk%20Assessment%20Dashboard.jpg)
![Portfolio Analysis](images/Portfolio%20analysis.jpg)  
![Stress Testing Results](images/Stress%20Test%20Dashboard.jpg)  
![Customer Demographics](images/Customer%20Insights%20Dashboard.jpg)

## 💡 Key Insights
- Bank maintains moderate lending strategy with LDR of 1.164
- Deposit base is well-diversified across customers (HHI: 0.00058)
- 99.97% of customers hold multiple products showing strong engagement
- European customers dominate at 44% with finance professionals concentrated
- Portfolio shows conservative customer behavior with low debt-to-income ratios

## 📊 Critical Findings
- **Business lending concentration at 59%** creates sector exposure risk
- **77% property-backed loans** indicates over-reliance on real estate
- **35.4% high-risk borrowers** concentrated among high-income clients
- **61.7% customers overleveraged** with loans exceeding deposits
- **Minimal unsecured lending** at 0.22% represents missed opportunities

## ⚠️ Risk Areas
- **Liquidity vulnerability**: 10% deposit withdrawal pushes LDR to dangerous 1.296 level
- **Geographic concentration**: 44% European customers creates regional dependency  
- **Occupational clustering**: Finance professionals represent concentration risk
- **Credit screening gaps**: High-income clients show unexpected risk patterns

## 🎯 Recommended Actions
- Set maximum LDR ceiling at 1.10 and launch deposit growth campaigns
- Cap business lending at 45% and expand retail loan products
- Diversify collateral types beyond property to equipment and guarantees
- Enhance credit screening with cash flow analysis for high-income applicants
- Build 15% emergency liquidity buffer for withdrawal scenarios
- Target customer acquisition outside Europe and finance sectors

## ⚡ Stress Test Results
| Stress Scenario | LDR Impact | Risk Level | Required Action |
|----------------|------------|------------|-----------------|
| 5% Loan Defaults | 1.11 | 🟡 Moderate | Increase provisions to 7% |
| 10% Deposit Withdrawals | 1.29 | 🔴 Critical | Emergency liquidity protocols |
| Combined Scenario | 1.227 | 🟠 High | Comprehensive crisis management |

**Key Takeaway**: Bank is more vulnerable to deposit flight than loan defaults.

## 🛠️ Built With
- **Python** - pandas, numpy, matplotlib, seaborn for data analysis
- **Jupyter Notebook** - Exploratory data analysis and statistical insights
- **Power BI Desktop** - Interactive dashboards and KPI visualization
- **DAX** - Custom measures and calculated fields

## 📂 Project Structure
```
banking-risk-dashboard/
├── data/
│   ├── Banking.csv
│   ├── banking-realtionships.csv
│   ├── gender.csv
│   └── investment-advisiors.csv
├── notebooks/
│   └── banking_project.ipynb     # Python analysis & insights
├── dashboard/
│   └── Bank Risk And Portfolio Analytics.pbix  # Power BI dashboard
├── images/
│   ├── Summary.jpg
│   ├── Risk Assessment Dashboard.jpg
│   ├── Portfolio analysis.jpg
│   ├── Stress Test Dashboard.jpg
│   └── Customer Insights Dashboard.jpg
├── requirements.txt
└── README.md
```

## 🚀 How to Run

### Prerequisites
- **Python 3.8+** with required packages (see requirements.txt)
- **Power BI Desktop** (free download from Microsoft)

### Setup Steps
1. **Clone the repository**
   ```bash
   git clone https://github.com/Amina-Afreen-M/Banking-Risk-and-Portfolio-Analytics-Dashboard
   cd Banking-project
   ```

2. **Install Dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run Python Analysis**
   ```bash
   jupyter notebook notebooks/banking_project.ipynb
   ```

4. **Open Power BI Dashboard**
   - Launch Power BI Desktop
   - Open `dashboard/Bank Risk And Portfolio Analytics.pbix`
   - Interact with filters and visuals

5. **Explore Insights**
   - Use dashboard filters to drill down by customer segments
   - Test different stress scenarios
   - Export insights for reporting

### Data Notes
- Original customer data analyzed in Python
- Loan and deposit data manually created in Power BI based on analysis insights
- All KPIs and metrics calculated using DAX measures

## 📄 License
MIT License - see [LICENSE](LICENSE) file for details

## 📧 Contact
**Amina Afreen M** - aminafreenm20@gmail.com  
Project Link: https://github.com/Amina-Afreen-M/Banking-Risk-and-Portfolio-Analytics.git