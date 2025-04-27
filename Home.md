# Wiki [maxim-klenov/currency-converter](https://github.com/maxim-klenov/currency-converter)
<details>
<summary><h2>Content</h2></summary>

- [Purpose and Functionality]()
- [System Architecture]()
- [Component Structure]()
- [Technology Stack]()
- [Core Functionality]()
- [Data Flow]()
- [Implementation Details]()
- [User Interface Structure]()
- [Summary]()
</details>

## Overview
This document provides a comprehensive overview of the Currency Converter repository, a lightweight web application that allows users to convert monetary values between different currencies using real-time exchange rates. The application features a clean, user-friendly interface with dropdown selectors for currencies and displays the current exchange rates.

For detailed information about project configuration and dependencies, see [Project Setup](https://deepwiki.com/maxim-klenov/currency-converter/2-project-setup). For in-depth explanations of the application components, see [Application Architecture](https://deepwiki.com/maxim-klenov/currency-converter/3-application-architecture).

### Purpose and Functionality
The Currency Converter is a client-side React application that:

- Converts monetary values between selected currencies
- Displays current exchange rates
- Formats currency values according to their respective standards
- Provides a simple, intuitive user interface

### System Architecture
The application follows a straightforward architecture centered around React components and external currency conversion libraries.
![structure](https://github.com/user-attachments/assets/587a9ff3-443f-43e4-b448-18896e76bb08)

### Component Structure
The application is built with a small number of React components, with the App component managing most of the logic and state.
![component-structure](https://github.com/user-attachments/assets/b282ae0c-62f2-4feb-a4bc-634560ba1e29)

### Technology Stack
The currency converter relies on these key technologies:
Technology | Purpose
-- | --
React 19 | UI framework 
currency-exchanger-js | Exchange rate API 
currency.js | Currency formatting
Vite | Build tool
GitHub Pages | Deployment 

### Core Functionality
The application provides these key features:

1. Currency Selection: Users can select source and target currencies from dropdown menus
2. Real-time Conversion: Amounts entered are converted using current exchange rates
3. Bi-directional Conversion: Users can enter values in either currency field
4. Currency Switching: A dedicated button allows swapping source and target currencies
5. Formatted Display: Currency values are displayed according to their respective formatting standards

### Data Flow
The following diagram illustrates how data flows through the application during a currency conversion operation:
![data-flow](https://github.com/user-attachments/assets/12f86daf-b159-4e80-801b-19bc7a12c0f5)

### Implementation Details
The core conversion logic is implemented in the main App component:

1. Currency State Management: The application tracks the selected source and target currencies using React state
```
const [fromCurrency, setFromCurrency] = useState('USD');
const [toCurrency, setToCurrency] = useState('RUB');
```
2. Exchange Rate Fetching: When currencies change, the app fetches the current exchange rate
```
useEffect(() => {
  const convertCurrency = async () => {
    try {
      const result = await Converter.convertOnDate(1, fromCurrency.toLowerCase(), toCurrency.toLowerCase(), new Date());
      setExchangeRate(result);
    } catch (error) {
      console.error(error);
    }
  };
  // ...
  convertCurrency();
}, [fromCurrency, toCurrency]);
```

3. Currency Conversion: The convertMoney function handles input changes and calculates converted values
```
const convertMoney = (e) => {
  // ...
  if (e.target.id === 'currency-from') {
    inputTo.value = currencyFormatters<FileRef file-url="https://github.com/maxim-klenov/currency-converter/blob/894bdc11/toCurrency" undefined  file-path="toCurrency">Hii</FileRef>;
  } else if (e.target.id === 'currency-to') {
    inputFrom.value = currencyFormatters<FileRef file-url="https://github.com/maxim-klenov/currency-converter/blob/894bdc11/fromCurrency" undefined  file-path="fromCurrency">Hii</FileRef>;
  }
}
```

### User Interface Structure
The application's UI consists of these core elements:
![user-interface-structure](https://github.com/user-attachments/assets/94e2a067-bf3a-4af5-8175-d5a9326bc69a)

### Summary
The Currency Converter is a focused, single-purpose application built with modern React practices. It leverages specialized libraries for currency operations while maintaining a clean, modular structure. The application's straightforward architecture makes it easy to understand and extend.

For more detailed information about specific aspects of the application, refer to the following pages:

- [Project Setup](https://deepwiki.com/maxim-klenov/currency-converter/2-project-setup) - Project configuration and dependencies
- [Application Architecture](https://deepwiki.com/maxim-klenov/currency-converter/3-application-architecture) - Detailed component structure
- [Currency Conversion Logic](https://deepwiki.com/maxim-klenov/currency-converter/4-currency-conversion-logic) - In-depth explanation of the conversion mechanism
- [Styling and UI](https://deepwiki.com/maxim-klenov/currency-converter/5-styling-and-ui) - User interface design and styling approach



