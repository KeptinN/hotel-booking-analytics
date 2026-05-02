# Hotel Booking Demand Analytics

## Project Objective
This project analyzes hotel booking demand to understand cancellation behaviour, booking timing, hotel-type differences, and seasonal demand patterns. The goal is to turn raw reservation data into operational insights that can support pricing, planning, and demand management decisions.

## Dataset
The analysis is based on the Hotel Booking Demand dataset, which contains booking records from two hotels in Portugal: a Resort Hotel and a City Hotel.

## Tools Used
- Python
- pandas
- matplotlib
- Jupyter Notebook

## Repository Structure
```bash
hotel-booking-analytics/
├── data/
│   ├── raw/
│   └── processed/
├── notebooks/
├── outputs/
│   └── figures/
├── reports/
├── sql/
└── README.md
```

## Key Findings

- The overall cancellation rate is **37.04%**, indicating substantial volatility between booked demand and realized stays.
- **City Hotel** bookings are canceled more frequently than **Resort Hotel** bookings (**41.73% vs 27.76%**), suggesting a less stable demand structure.
- The dataset is weighted toward **City Hotel** demand, which represents **66.45%** of all bookings and strongly influences overall booking behaviour.
- **City Hotel** also shows a higher **average ADR** than **Resort Hotel** (**105.30 vs 94.95**), meaning the higher-revenue segment also carries higher cancellation exposure.
- Average **lead time** is longer for **City Hotel** bookings (**109.74 days**) than for **Resort Hotel** bookings (**92.68 days**), which may be associated with greater cancellation risk.
- Monthly booking volume shows visible seasonality, which suggests that pricing, staffing, and room planning decisions should be evaluated over time rather than through overall averages alone.


## Business Implications

- Hotel managers should treat confirmed bookings with caution, especially in segments with high cancellation behaviour.
- The City Hotel segment may require tighter booking policies, overbooking controls, or more targeted forecasting approaches.
- Since higher ADR and higher cancellation risk appear together in the City Hotel segment, revenue planning should account for both pricing performance and booking reliability.
- Seasonal demand swings suggest the need for month-level planning in staffing, inventory, and promotional decisions.


## Visualizations

### Monthly Booking Volume
![Monthly Booking Volume](outputs/figures/monthly_booking_volume.png)

### Cancellation Rate by Hotel Type
![Cancellation Rate by Hotel Type](outputs/figures/cancellation_rate_by_hotel.png)

### Booking Distribution by Hotel Type
![Booking Distribution by Hotel Type](outputs/figures/booking_distribution_by_hotel.png)

### Average ADR by Hotel Type
![Average ADR by Hotel Type](outputs/figures/average_adr_by_hotel.png)

### Average Lead Time by Hotel Type
![Average Lead Time by Hotel Type](outputs/figures/average_lead_time_by_hotel.png)


## Next Steps
- Explore cancellation behaviour by market segment and distribution channel.
- Compare ADR patterns over time and across booking segments.
-  Investigate whether longer lead times are associated with higher cancellation rates.
- Build a dashboard version of the analysis in Power BI.