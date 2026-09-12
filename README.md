# Currency and Cryptocurrency Converter 💱₿

![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

## About the Project ✨

This project, initially developed from an introductory JavaScript lesson at [DevClub](https://www.devclub.com.br/), has been **significantly expanded and enhanced** to become an **interactive web tool for converting fiat currencies and the Bitcoin cryptocurrency**. My primary goal was to create a robust and functional interface capable of performing accurate conversions between various global currencies and Bitcoin.

With this project, I demonstrate my skills in integrating **two distinct external APIs** — the **Exchangerate API** for traditional currency quotes and the **Binance API** for **Bitcoin** quotes in real-time. Furthermore, the project addresses the importance of security in managing the Exchangerate API key using environment variables. This was an enriching challenge that led me to explore more advanced areas of JavaScript, complex APIs, and to refine my research and problem-solving capabilities, **going far beyond what was initially proposed in the lesson**.

---

## 💻 Technologies Used

Here are the technologies I used to build this project:

![HTML5](https://img.shields.io/badge/html5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/css3-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/javascript-%23323330.svg?style=for-the-badge&logo=javascript&logoColor=%23F7DF1E)
![Exchangerate API](https://img.shields.io/badge/Exchangerate%20API-4A90E2?style=for-the-badge&logo=appveyor&logoColor=white)
![Binance API](https://img.shields.io/badge/Binance%20API-FCD535?style=for-the-badge&logo=binance&logoColor=black)
![REST API](https://img.shields.io/badge/REST%20API-00599C?style=for-the-badge&logo=rest&logoColor=white)
![Git](https://img.shields.io/badge/git-%23F05033.svg?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/github-%23121011.svg?style=for-the-badge&logo=github&logoColor=white)
![VS Code](https://img.shields.io/badge/VS%20Code-007ACC?style=for-the-badge&logo=visual-studio-code&logoColor=white)

---

## ✨ Features

*   **Fully Responsive Design:** Layout that adapts fluidly and elegantly for viewing on **desktops, tablets, and smartphones**, offering a consistent and optimized user experience.

*   **Fiat Currency Conversion:** Performs conversions between various traditional currencies (e.g., BRL, USD, EUR) with real-time quotes via Exchangerate API.

*   **Bitcoin Conversion:** Allows conversion of Bitcoin to and from fiat currencies, using real-time quotes via Binance API (accessed via a public link).

*   **Integration with Two Distinct APIs:** Manages and consumes data from two different API sources (Exchangerate and Binance).

*   **Dynamic DOM Manipulation:** Real-time updating of the user interface with conversion results.

*   **Secure Exchangerate API Key Management:** Secure implementation using environment variables.

---

## 📸 Project Visualization

Check out the responsive design of the project across different devices:

<p align="center">
  <img src="https://raw.githubusercontent.com/lucaspalmasanches/Currency-and-Cryptocurrency-Converter/main/assets/ConversorMoedaDesktop.png" alt="Currency and Cryptocurrency Converter - Desktop Version" width="40%">
  <img src="https://raw.githubusercontent.com/lucaspalmasanches/Currency-and-Cryptocurrency-Converter/main/assets/ConversorMoedaTablet.png" alt="Currency and Cryptocurrency Converter - Tablet Version" width="28%">
  <img src="https://raw.githubusercontent.com/lucaspalmasanches/Currency-and-Cryptocurrency-Converter/main/assets/ConversorMoedaCelular.png" alt="Currency and Cryptocurrency Converter - Mobile Version" width="18%">
</p>

---

## 🚀 How to Run the Project (Locally)

To run this project on your local machine, follow the steps below:

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/lucaspalmasanches/Currency-and-Cryptocurrency-Converter.git
    ```

2.  **Navigate to the project directory:**
    ```bash
    cd Currency-and-Cryptocurrency-Converter
    ```

3.  **Configure the Exchangerate API Key (Essential):**
    *   **Important:** The API key is sensitive information and **must not be committed to Git**. This repository is already configured with a `.gitignore` file to ignore `.env`.
    *   For the project to work locally, you need to provide your own Exchangerate API key (obtained for free from their website).
    *   **Create a file named `.env`** in the root of the project (in the same folder as `index.html`).
    *   Inside the `.env` file, add your API key in the following format:
        ```
        EXCHANGERATE_API_KEY="YOUR_EXCHANGERATE_API_KEY_HERE"
        ```
        *   **Replace `"YOUR_EXCHANGERATE_API_KEY_HERE"` with your actual key.**
    *   **Note:** The Binance API is accessed directly via a public link and does not require key configuration. This project accesses the APIs directly from JavaScript in the browser. For local development, the Exchangerate API key will be read from the execution environment. For a production deployment (e.g., GitHub Pages), the recommended practice is to use a backend (server) to mediate calls to the **Exchangerate API**, protecting your key from being exposed in client-side code.

4.  **Open the `index.html` file:**
    *   Simply open the `index.html` file in your preferred web browser to view and interact with the converter.

---

## 📚 Learnings

This project was a valuable and challenging experience, consolidating and expanding my knowledge in:

*   **Responsive Development:** Implementation of a layout that perfectly adapts to different devices (desktop, tablet, and mobile), **going far beyond the initial scope of the lesson**.

*   **Debugging and Bug Fixing:** Enhanced ability to identify and resolve issues in JavaScript, ensuring the application's robustness.

*   **Integration of Multiple Distinct APIs:** Management and consumption of data from two different API sources (Exchangerate for fiat currencies and Binance for Bitcoin).

*   **Asynchronous JavaScript:** Use of `fetch` and `async/await` to handle API requests efficiently and robustly.

*   **In-depth DOM Manipulation:** Creation of dynamic and responsive interfaces that react to API data and user interactions.

*   **Security in Development:** The importance and correct implementation of Exchangerate API key management with `.env` and `.gitignore`.

*   **Research and Problem-Solving Skills:** Overcoming complex challenges, such as integrating APIs from different domains and handling Bitcoin data, by seeking solutions for advanced functionalities.

*   **Semantic HTML and Optimization:** Clear web content structuring and adaptable styling for a functional and aesthetically aligned user interface.

*   **Version Control:** Efficient code management with Git and GitHub.

---

## Let's Connect! 🤝

I'm always open to new connections, opportunities, and challenges. Feel free to reach out!

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/lucas-palma-sanches-082902426)
[![E-mail](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:lucaspalma331@gmail.com)
