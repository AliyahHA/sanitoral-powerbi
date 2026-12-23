# Sanitoral: a Power BI dashboard to track project performance

Sanitoral is an international oral care company (fictional, for this training project). Its project office needed to see, at a glance, which IT and Marketing projects are going over budget, running late or delivering less than planned. I built a Power BI dashboard that compares each project phase with its plan. It flags any phase that's 15% or more off on cost, duration or deliverables, and it gives each level of director the view they need.

**Tools:** Power BI Desktop · Power Query · DAX
**Project:** OpenClassrooms Data Analyst path, project 7 (July 2026)

## The need

- **3 users, 9 user stories:** the CEO, Regional Directors and Country Directors each have 3.
- **104 projects from 2018 to early 2022**, in 4 regions and 52 countries. IT projects have 6 phases and Marketing projects have 4, for a total of **520 phases**.
- **One alert rule:** a phase is in alert if its cost, duration or number of deliverables is **15% or more** off plan.

The scoping note (`Note_de_cadrage_Sanitoral_EN.pdf`) sets out the brief.

## What I did

1. **Cleaned the 7 Excel sheets in Power Query:**
   - promoted the headers and removed the title rows
   - fixed the data types and removed blank rows
   - renamed columns so they match across tables

   Every step is saved, so a weekly refresh repeats them automatically.
2. **Solved the key problem.** Project ID alone couldn't link plans to actuals, because each project appears once per phase. I created a composite key, `ID = Project ID & " - " & Phase`, so each phase matches exactly one actual cost, duration and deliverable count.
3. **Built the data model:** 7 tables and 6 relationships. Plans are the fact table; project type, location and country profile are dimensions, linked many-to-one. The three actuals tables are linked one-to-one.
4. **Wrote the calculations in DAX:**
   - **Deviation columns:** `Cost_Dev%`, `Dur_Dev%` and `Del_Dev%`.
   - **`Alert_Flag`:** shows "Alert" when any of the three deviations is 15% or more.
   - **Planned and actual end dates.**
   - **Measures:** total projects, projects in alert, % in alert, and the average of each deviation.
5. **Designed 10 tabs:**
   - **6 dashboard tabs:** global overview, delays & performance, KPI details, and one tab each for the CEO, Regional Directors and Country Directors.
   - **4 documentation tabs** for the project office: the data model explained, the product strategy canvas, the data preparation steps, and my analysis.

## Key findings

- **Costs are out of control:** phases cost **53% more** than planned on average.
- **IT projects** overrun their budgets far more than Marketing projects. IT budgets are underestimated at the planning stage.
- **Fewer deliverables:** teams deliver **10% less** than planned, so the portfolio pays more and gets less.
- **4 projects are critical:** projects 86, 87, 88 and 91 are **147% to 165% over budget**.
- **3 countries are the most delayed:** Croatia, Egypt and La Réunion.

**What I recommended:**
- **Projects 86, 87, 88 and 91:** have the CEO review them and decide whether to continue, restructure or stop each one.
- **IT budgets:** add a 20–30% buffer at the planning stage.
- **Croatia, Egypt and La Réunion:** have Regional Directors work directly with those Country Directors on the causes of the delays.
- **Deliverable targets:** revisit them.

## Open it

Open `PowerBi report p7.pbix` in [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows). If Power BI asks for the data source, point it to the Excel file in `data/`.

## Repository contents

| File | Content |
|---|---|
| `PowerBi report p7.pbix` | The dashboard (final deliverable) |
| `data/` | The Sanitoral data (7 sheets) and the data dictionary, in French and English |
| `Note_de_cadrage_Sanitoral_EN.pdf` | The scoping note |
| `Sanitoral_Blueprint_Final.docx` | My blueprint: data model, DAX, and every tab and visual mapped to the user stories |
| `ELGAILY-AHMED-Aliyah-P7-Powerbi-20-07-26.zip` | The zip submitted to OpenClassrooms (contains the same .pbix) |
