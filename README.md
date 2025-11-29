# Olympic Data Analysis - Power BI Dashboard

A comprehensive Power BI dashboard analyzing Olympic Games data, providing insights into athlete performance, country rankings, and medal distributions across various disciplines.

## Project Overview

This Power BI project delivers an interactive and visually compelling analysis of Olympic Games data, featuring multiple dashboards that enable users to explore athlete achievements, country performance metrics, and overall competition statistics from the Paris 2024 Olympics.

## Dashboard Preview

### Home Dashboard
![Home Dashboard](Images/Home.png)

### Overview Dashboard
![Overview Dashboard](Images/Overview.png)

### Athletes Analysis
![Athletes Dashboard](Images/Athelets.png)

### Country Performance
![Country Dashboard](Images/Country.png)

## Project Structure

```
Olympic data Analysis/
│
├── dataset/
│   ├── Countries with Flags URL.csv    # Country information with flag URLs
│   └── medallists.csv                   # Detailed medal winners data
│
├── Images/                              # Dashboard screenshots
│   ├── Home.png
│   ├── Overview.png
│   ├── Athelets.png
│   └── Country.png
│
└── README.md                            # Project documentation
```

## Data Sources

### Countries with Flags URL Dataset
- **Country**: Country name
- **Country code**: ISO country code
- **Region**: Geographic region (EMEA, LATAM, etc.)
- **Flag**: URL to country flag images

### Medallists Dataset
- **medal_date**: Date of medal achievement
- **medal_type**: Type of medal (Gold, Silver, Bronze)
- **name**: Athlete name
- **gender**: Athlete gender
- **country**: Country represented
- **nationality**: Athlete nationality
- **discipline**: Sport discipline
- **event**: Specific event competed in
- **birth_date**: Athlete's date of birth

## Key Features

- **Interactive Dashboards**: Navigate through multiple views including Home, Overview, Athletes, and Country analysis
- **Medal Analysis**: Track gold, silver, and bronze medal distributions
- **Country Performance**: Compare country performances across different disciplines
- **Athlete Insights**: Explore individual athlete achievements and demographics
- **Visual Analytics**: Dynamic charts and visualizations for data-driven insights
- **Regional Breakdown**: Analyze performance by geographic regions

## Technologies Used

- **Power BI Desktop**: Primary tool for dashboard creation and data visualization
- **CSV Data Files**: Source data in structured format
- **DAX (Data Analysis Expressions)**: For calculated measures and columns
- **Power Query**: Data transformation and cleaning

## Getting Started

### Prerequisites
- Microsoft Power BI Desktop (latest version)
- Basic understanding of Power BI interface

### Installation & Usage

1. **Clone the repository**
   ```bash
   git clone https://github.com/dharun36/olympics-data-analysis.git
   ```

2. **Open Power BI File**
   - Launch Power BI Desktop
   - Open the `.pbix` file from the project directory

3. **Refresh Data** (if needed)
   - Click on "Refresh" in the Home ribbon to update data from CSV files

4. **Explore Dashboards**
   - Navigate through different pages using the dashboard tabs
   - Interact with visuals using filters and slicers

## Dashboard Descriptions

### Home
Landing page providing navigation and overview of available dashboards.

### Overview
High-level statistics and key performance indicators for the Olympic Games.

### Athletes
Detailed analysis of athlete performance, including:
- Top medal winners
- Performance by gender
- Age distribution of medallists

### Country
Country-specific insights featuring:
- Medal count by country
- Regional performance comparison
- Country rankings with flag representations

## Insights & Analytics

This dashboard enables analysis of:
- **Medal Distribution**: Understand which countries dominate specific sports
- **Temporal Trends**: Track medal achievements over the competition period
- **Demographic Analysis**: Explore athlete age, gender, and nationality patterns
- **Discipline Performance**: Identify strongest disciplines for each country
- **Regional Comparisons**: Compare EMEA, LATAM, and other regional performances

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is available for educational and analytical purposes.

## Author

**Dharun**
- GitHub: [@dharun36](https://github.com/dharun36)

## Acknowledgments

- Olympic Games data source
- Power BI community for visualization inspiration
- Flag images hosted on imgbb.com

## Contact

For questions or feedback, please open an issue in the GitHub repository.

---

Made with Power BI
