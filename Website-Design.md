# Weather Website Redesign Overview

**Website:**  
https://weather.op-bit.nz/

This update focuses on redesigning the widgets located in fullstack/src/components/widget.jsx. The main goal was to improve the UI and graph visuals to create a cleaner, more readable presentation of data, consistent with the frontend UI/UX redesign efforts.

# Key Details

* No changes were made to backend data flow or database calls, ensuring full compatibility and no disruption to existing backend functionality.

* The redesign builds upon prototyping and UX design ideas developed by previous project groups, incorporating their insights to enhance the frontend user experience.

* These changes improve frontend presentation only without affecting underlying data logic or API integration.

* To review the updated widgets with live data, follow the Docker database setup instructions provided in the related documentation. This allows side-by-side comparison between the new and old widget implementations.

* This approach supports iterative frontend development focused on usability and aesthetics, while maintaining backend stability and reliability.

---

## Sources and References

- [Frontend Research · Wiki](https://github.com/OtagoPolytechnic/Cloudy-with-a-Chance-of-LoRa/wiki/Frontend-Research)  
- [Cloud Analyzer · Wiki](https://github.com/OtagoPolytechnic/Cloudy-with-a-Chance-of-LoRa/wiki/Cloud-Analyzer)  
- [Backend · Wiki](https://github.com/OtagoPolytechnic/Cloudy-with-a-Chance-of-LoRa/wiki/Backend)  
- [Redesign Weather Website · Wiki](https://github.com/OtagoPolytechnic/Cloudy-with-a-Chance-of-LoRa/wiki/Redesign-weather-website)  
- [Prisma Database Schema (for local testing)](https://github.com/OtagoPolytechnic/Cloudy-with-a-Chance-of-LoRa/wiki/Database-Server)  
- [Deployment Process](https://github.com/OtagoPolytechnic/Cloudy-with-a-Chance-of-LoRa/wiki/Deployment-2025)  

---

## Site Visual Comparison

**Old Site:**  
![Old Site](https://github.com/user-attachments/assets/22de58b2-87b6-40a7-8991-6248efa695ac)

**New Site:**  
![New Site 1](https://github.com/user-attachments/assets/8a5ea680-016e-4ef9-9dc7-ec2f307787a6)  
![New Site 2](https://github.com/user-attachments/assets/f6fccce2-7125-471c-8ba5-9a38f49aaab7)  
![New Site 3](https://github.com/user-attachments/assets/b6313926-4c15-418b-b9bc-c43c1abfc7c2)

---

## Codebase Changes

### Main Project Folder  
- `/fullstack` — Focus of redesign and development

### Key Edited Files  
- [`/fullstack/src/components/widget.jsx`](https://github.com/OtagoPolytechnic/Cloudy-with-a-Chance-of-LoRa/blob/main/fullstack/src/components/widget.jsx)  
  *Reason:* Ensure API connectivity, refactor graphs and widgets layout for reusability  
- Impacted:  
  [`/fullstack/src/components/graphs`](https://github.com/OtagoPolytechnic/Cloudy-with-a-Chance-of-LoRa/tree/main/fullstack/src/components/graphs)

### New Page Routes Added  
- [CO2 Page](https://github.com/OtagoPolytechnic/Cloudy-with-a-Chance-of-LoRa/tree/main/fullstack/src/app/co2)  
- [Cloud AI Page](https://github.com/OtagoPolytechnic/Cloudy-with-a-Chance-of-LoRa/tree/main/fullstack/src/app/cloudAi)  
- [Weather Page](https://github.com/OtagoPolytechnic/Cloudy-with-a-Chance-of-LoRa/tree/main/fullstack/src/app/weather)  
- [Landing Page](https://github.com/OtagoPolytechnic/Cloudy-with-a-Chance-of-LoRa/blob/main/fullstack/src/app/page.jsx)  
- [About Page](https://github.com/OtagoPolytechnic/Cloudy-with-a-Chance-of-LoRa/tree/main/fullstack/src/app/about)

---

## Landing Page Components

Located at `/fullstack/src/app/LandingPageComponents`, including:  

- [ClothingSuggestionIcons.jsx](https://github.com/OtagoPolytechnic/Cloudy-with-a-Chance-of-LoRa/blob/main/fullstack/src/app/LandingPageComponents/ClothingSuggestionIcons.jsx)  
- [LocationDetails.js](https://github.com/OtagoPolytechnic/Cloudy-with-a-Chance-of-LoRa/blob/main/fullstack/src/app/LandingPageComponents/LocationDetails.js)  
- [MoreConditions.js](https://github.com/OtagoPolytechnic/Cloudy-with-a-Chance-of-LoRa/blob/main/fullstack/src/app/LandingPageComponents/MoreConditions.js)  
- [NavigationBar.js](https://github.com/OtagoPolytechnic/Cloudy-with-a-Chance-of-LoRa/blob/main/fullstack/src/app/LandingPageComponents/NavigationBar.js)  
- [SearchHeader.js](https://github.com/OtagoPolytechnic/Cloudy-with-a-Chance-of-LoRa/blob/main/fullstack/src/app/LandingPageComponents/SearchHeader.js)  
- [SevenDayForecast.js](https://github.com/OtagoPolytechnic/Cloudy-with-a-Chance-of-LoRa/blob/main/fullstack/src/app/LandingPageComponents/SevenDayForecast.js)  
- [SunriseSunset.js](https://github.com/OtagoPolytechnic/Cloudy-with-a-Chance-of-LoRa/blob/main/fullstack/src/app/LandingPageComponents/SunriseSunset.js)  
- [TodayForecast.js](https://github.com/OtagoPolytechnic/Cloudy-with-a-Chance-of-LoRa/blob/main/fullstack/src/app/LandingPageComponents/TodayForecast.js)

---

## Key Closed Issues

- Issues closed by Cameron Yeoman & Tylor Bennit during S1 2025  
  - [User: ChubbyLobsters](https://github.com/OtagoPolytechnic/Cloudy-with-a-Chance-of-LoRa/issues?q=is%3Aissue%20state%3Aclosed%20author%3AChubbyLobsters)  
  - [User: TylorJB](https://github.com/OtagoPolytechnic/Cloudy-with-a-Chance-of-LoRa/issues?q=is%3Aissue%20state%3Aclosed%20author%3ATylorJB)

---

## Key Improvements Needed

- Improve Error Handling for API and Website for Clearer Diagnostics — [Issue #226](https://github.com/OtagoPolytechnic/Cloudy-with-a-Chance-of-LoRa/issues/226)  
- Re-add Weather Emojis to Today’s Forecast Component — [Issue #227](https://github.com/OtagoPolytechnic/Cloudy-with-a-Chance-of-LoRa/issues/227)  
- Enhance Search Bar to Suggest Available Pages Based on Common Word Searches — [Issue #228](https://github.com/OtagoPolytechnic/Cloudy-with-a-Chance-of-LoRa/issues/228)  
- Fix Case Sensitivity Issue Preventing About Page Images from Displaying — [Issue #229](https://github.com/OtagoPolytechnic/Cloudy-with-a-Chance-of-LoRa/issues/229)  
- Improve Cloud AI Page UI and Integrate Image Input → Analysis Flow — [Issue #230](https://github.com/OtagoPolytechnic/Cloudy-with-a-Chance-of-LoRa/issues/230)  
- Refactor Page Component Layouts & Styling for Better UI/UX Consistency — [Issue #231](https://github.com/OtagoPolytechnic/Cloudy-with-a-Chance-of-LoRa/issues/231)  
- Refactor Frontend Background Styling Using Tailwind with Locally Stored Image — [Issue #232](https://github.com/OtagoPolytechnic/Cloudy-with-a-Chance-of-LoRa/issues/232)  
- Fix Mobile Navbar Scroll Behavior for Consistent UX/UI — [Issue #233](https://github.com/OtagoPolytechnic/Cloudy-with-a-Chance-of-LoRa/issues/233)  
- Add Smooth Loading Screen Between Page Transitions — [Issue #234](https://github.com/OtagoPolytechnic/Cloudy-with-a-Chance-of-LoRa/issues/234)  
- Improve Responsiveness & Layout Overflow Control Across Screen Sizes — [Issue #235](https://github.com/OtagoPolytechnic/Cloudy-with-a-Chance-of-LoRa/issues/235)  
- Replace Dummy Data in SevenDayForecast and TodayForecast with API Backend Data — [Issue #237](https://github.com/OtagoPolytechnic/Cloudy-with-a-Chance-of-LoRa/issues/237)  

---

## Other Issues To Work On

- [General Issues](https://github.com/OtagoPolytechnic/Cloudy-with-a-Chance-of-LoRa/issues)

---

## Additional Resources

- [Website Work 2025 S2 · Wiki](https://github.com/OtagoPolytechnic/Cloudy-with-a-Chance-of-LoRa/wiki/Website-Work-2025-S2)
