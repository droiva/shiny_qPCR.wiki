Welcome to the shiny_qPCR wiki!

This instructions explain how to prepare your data to use it with this app.

1. Transform your Excel/CSV data sheet, leaving only **Sample**, **Detector**, **Task** and **Ct** columns.

2. Change all "Undet." in Ct column for **NA**.

3. Export that file as **.csv**. It should look something like this:

![](https://github.com/droiva/shiny_qPCR/blob/master/Wiki_images/Screenshot_1.png)

4. Create a **.csv** (e.g. in Excel) with two columns: **Sample** and **Group**. The latter column should state the group of the sample (for example, KO/WT). The .csv should look like this:

![](https://github.com/droiva/shiny_qPCR/blob/master/Wiki_images/Screenshot_2.png)

5. Open the Shiny app from **RStudio**, load the Data and Design files and press "Analizar datos". 