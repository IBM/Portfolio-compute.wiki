Welcome to the Portfolio-compute wiki!

# Short Name

Computing Analytics on an Investment Portfolio

# Short Description

Compute prices, sensitivities, and properties on holdings within the Investment Portfolio using the Instrument Analytics service.

# Offering Type
Emerging Technologies

# Introduction

Leverage full revaluation cashflow models in a single line of code to more readily integrate sophisticated analysis into end-user applications. Upload portfolios in the CSV format currently used in production by the industry, pull down results automatically to CSV or to be displayed in a web app.

# Authors

* [Rob Seidman](https://www.ibm.com/blogs/bluemix/author/rob-seidman/)

# Code

* https://github.com/IBM/Portfolio-Optimize

# Demo

* https://youtu.be/Ftv8UeUoqL4

# Video

* N/A

# Overview
This journey demonstrates how to compute a series of analytics on a set of investments maintained in the Investment Portfolio service and make use of the results.

The Investment Portfolio service is used to manage and store portfolios and financial security information such as the set of eligible investments, benchmarks, and user portfolios. In this journey, users can upload their holdings via CSV file in the same format currently used in production by financial institutions.

The Instruments Analytics service is used to compute analytics on securities. This service is pre-integrated with market data and leverages a wide set of financial models. These financial models are cashflow generation models, meaning they project all cash flow a given security is going to make over its lifespan in order to calculate properties of financial securities such as current value (using present value of the cash flows) or sensitivities (to see how much cashflows change when incremental changes are made to various model inputs).

This journey walks you through the steps required to build a web app integrating this sophisticated analysis. It includes a simplified user interface that will demonstrate how to collect information on what to compute from the user, and either display results in a web app or return them in CSV format for analysis on a user’s desktop or other application.

# Flow
* [FlowDiagram](https://ibm.ent.box.com/file/237016227908)

Flow Steps:
1. The user/firm seeds the Investment Portfolio service with information prior to running, including eligible investments, benchmarks, and any user portfolios. This in turn populates choice in the UI.
2. The user accesses the web interface and supplies their goals, requirements, and constraints.
3. The client preferences are submitted and supplemented with information from the Portfolio Service to construct the optimizer payload submitted to the Portfolio Optimizer Service.
4. The results of the optimization are returned to the user interface for subsequent iteration or analysis. 

# Included components
* [Investment Portfolio](https://console.bluemix.net/catalog/services/investment-portfolio?cm=IBMCode-_--_-included_components-_-investment-portfolio&cm_sp=dw-bluemix-_-code-_-devcenter&cm_mc_uid=&cm_mc_sid_50200000=&env_id=ibm%3Ayp%3Aus-south)
* [Portfolio Optimization](https://console.bluemix.net/docs/services/fss-financial-optimization-service/aboutPortfolioOptimization.html?cm_mc_uid=36864466596414929688669&cm_mc_sid_50200000=#about_portfolio_optimization)
* [Cloud Foundry](https://cloudfoundry.org/?cm=IBMCode-_--_-included_components-_-cloud-foundry)
# Featured technologies
* [IBM Cloud for Financial Services](https://developer.ibm.com/finance/)
* [Cloud](https://developer.ibm.com/code/technologies/cloud/?cm=IBMCode-_--_-featured_technologies-_-cloud)
* [Platform as a Service](https://developer.ibm.com/code/technologies/paas/?cm=IBMCode-_--_-featured_technologies-_-paas)

# Blog(s)
What’s a financial security worth? A smart trader might tell you, “whatever somebody else is willing to pay for it.” While that might technically ring true, a more academic answer might be, “by observing the present value of its cashflows”. This results in what is known as the “Fair Value”, or “Theoretical Value” of a financial security which may serve as an anchor point when negotiating a trade, or provide a good opening bid/ask for a net new security that doesn’t have a trade history. Great, so now we know how to price a security, all we have to do is generate those future cash flows and discount them back to the present using the appropriate interest rate. So, how do you project those cashflows?

There is no shortage of opinions as to what the market might look like tomorrow. Research analysts devote their careers to the understanding of how a given company, industry, or whole market might react to changing business landscapes. Quantitative models can be leveraged to perform rigorous projections of how market factors might move with respect to their historical, statistical properties and co-movements with other factors. In short, we just need to leverage a set of financial models trusted by the industry to generate cashflows for each type of security.

For decades IBM Algorithmics has helped some of the world’s largest financial institutions to manage their risk using a curated collection of financial models. We’ve bringing that same capability to the cloud through a new set of Bluemix services. The Instrument Analytics services leverage the powerful IBM Algorithmics® security valuation models to compute analytics on financial securities. What makes these models so powerful is that they project the behavior, usually the cashflows produced throughout the life of the security, in order to arrive at a value even if no current valuation exists. The Instrument Analytics services support the computation of a theoretical or market calibrated valuation, and all relevant associated analytics, for investment securities. This type of analysis would appeal to…

•	Front office traders searching for acceptability in an offer made by their broker.
•	Fintech developers looking to answer quantitative questions within investment management.
•	Risk managers looking to understand sensitivities to various market movements in order to hedge or insure investment portfolios.
•	Small to medium financial institutions struggling to perform the analysis required by financial regulations.

This journey demonstrates the next step in these financial models’ evolution. Whereas previously the burden lay in data selection and curation, model configuration, and supporting the vast computational infrastructure required, we can now leverage the power of these models in a single line of code – a RESTful API call. When you complete this journey, you’ll have a good understanding on how to:

•	Use the Investment Portfolio service to store and retrieve investment holdings over time, using the CSV file format used by production clients today.
•	Request a series of analytics from the Instrument Analytics service on the holdings in your portfolio.
•	Integrate those results into a GUI or download them directly to CSV for further analysis or integration.

With this set of tools, we expect this robust analysis to become more pervasive. By reducing friction and making the analysis easier to access, we hope to raise the standard for the industry at large as the next generation of financial technology is pioneered.


# Related Blog(s)
* 


# Links
* [Next-Gen risk management in a changing marketplace](https://developer.ibm.com/finance/2017/03/15/next-gen-risk-management-systems-changing-marketplace/)
* [Stress Testing Investment Portfolios](https://developer.ibm.com/code/patterns/create-a-stress-test-app-for-investment-portfolios/)
* [Constructing a Socially Responsible Investment Portfolio](https://developer.ibm.com/code/patterns/construct-a-socially-responsible-investment-portfolio/)
