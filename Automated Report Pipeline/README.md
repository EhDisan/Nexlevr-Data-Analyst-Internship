# Automated Report Pipeline -Advanced Track

An automated weekly marketing and sales reporting pipeline built with **Google Sheets** and **Google Apps Script**. Raw channel-level records from `Raw_Data` are aggregated by week into `Weekly_Dashboard` with calculated metrics (`Total Orders`, `Total Revenue ($)`, `Ad Spend ($)`, `Net Profit ($)`, and `ROAS (x)`), a totals/average row, refresh timestamp, and a weekly time-driven trigger.

- **Google Sheet & Dashboard:** https://docs.google.com/spreadsheets/d/1es7_kTmQJViu2WLvjtFY0qsaec0opGkLCdjWkY85k48/edit?usp=sharing

## Dataset Summary (`Raw_Data`)
- **Columns:** `Date`, `Week_Label`, `Channel`, `Orders`, `Revenue`, `Ad_Spend`
- **Coverage:** 50 rows across 17 weeks (`Week 1 (Oct 05)` to `Week 17 (Jan 25)`) across `Organic Search`, `Paid Social`, and `Email Marketing`.

## Automation & Workflow
1. **Data Ingestion:** Raw entries are maintained in the `Raw_Data` tab.
2. **Aggregation & Formatting (`refreshWeeklyReport`):** Groups rows by `Week_Label`, computes weekly totals, net profit, and ROAS, rebuilds `Weekly_Dashboard`, updates `Last Pipeline Refresh`, and adds a dynamic `Total / Average` summary row.
3. **Weekly Trigger:** Configured as a weekly time-driven trigger (`Week timer`) in Google Apps Script so the report refreshes automatically on schedule.

## Apps Script Code (`Code.gs`)

```javascript
function refreshWeeklyReport() {
  const ss = SpreadsheetApp.getActiveSpreadsheet();
  const rawSheet = ss.getSheetByName('Raw_Data');
  const dashSheet = ss.getSheetByName('Weekly_Dashboard');

  if (!rawSheet || !dashSheet) {
    throw new Error('Make sure both "Raw_Data" and "Weekly_Dashboard" tabs exist.');
  }

  const rawData = rawSheet.getDataRange().getValues();
  const rows = rawData.slice(1);

  const weeklyMap = {};
  const weekOrder = [];

  rows.forEach(row => {
    const weekLabel = row[1];
    const orders = Number(row[3]) || 0;
    const revenue = Number(row[4]) || 0;
    const adSpend = Number(row[5]) || 0;

    if (!weekLabel) return;

    if (!weeklyMap[weekLabel]) {
      weeklyMap[weekLabel] = { orders: 0, revenue: 0, adSpend: 0 };
      weekOrder.push(weekLabel);
    }

    weeklyMap[weekLabel].orders += orders;
    weeklyMap[weekLabel].revenue += revenue;
    weeklyMap[weekLabel].adSpend += adSpend;
  });

  dashSheet.getRange('A1:G30').clearContent().clearFormat();

  const timestamp = Utilities.formatDate(new Date(), Session.getScriptTimeZone(), 'yyyy-MM-dd HH:mm:ss');
  dashSheet.getRange('A1').setValue('Weekly Automated Performance Dashboard').setFontSize(14).setFontWeight('bold');
  dashSheet.getRange('A2').setValue('Last Pipeline Refresh: ' + timestamp).setFontStyle('italic').setFontColor('#555555');

  const headers = [['Week', 'Total Orders', 'Total Revenue ($)', 'Ad Spend ($)', 'Net Profit ($)', 'ROAS (x)']];
  dashSheet.getRange('A4:F4')
    .setValues(headers)
    .setFontWeight('bold')
    .setBackground('#1a73e8')
    .setFontColor('#ffffff');

  const outputRows = weekOrder.map(week => {
    const item = weeklyMap[week];
    const netProfit = item.revenue - item.adSpend;
    const roas = item.adSpend > 0 ? Number((item.revenue / item.adSpend).toFixed(2)) : 0;
    return [week, item.orders, item.revenue, item.adSpend, netProfit, roas];
  });

  if (outputRows.length > 0) {
    const dataRange = dashSheet.getRange(5, 1, outputRows.length, 6);
    dataRange.setValues(outputRows);
    dashSheet.getRange(5, 2, outputRows.length, 1).setNumberFormat('#,##0');
    dashSheet.getRange(5, 3, outputRows.length, 3).setNumberFormat('$#,##0');
    dashSheet.getRange(5, 6, outputRows.length, 1).setNumberFormat('0.00"x"');

    const totalRowIndex = 5 + outputRows.length;
    const lastDataRow = totalRowIndex - 1;
    dashSheet.getRange(totalRowIndex, 1).setValue('Total / Average');
    dashSheet.getRange(totalRowIndex, 2).setFormula(`=SUM(B5:B${lastDataRow})`).setNumberFormat('#,##0');
    dashSheet.getRange(totalRowIndex, 3).setFormula(`=SUM(C5:C${lastDataRow})`).setNumberFormat('$#,##0');
    dashSheet.getRange(totalRowIndex, 4).setFormula(`=SUM(D5:D${lastDataRow})`).setNumberFormat('$#,##0');
    dashSheet.getRange(totalRowIndex, 5).setFormula(`=SUM(E5:E${lastDataRow})`).setNumberFormat('$#,##0');
    dashSheet.getRange(totalRowIndex, 6).setFormula(`=ROUND(C${totalRowIndex}/D${totalRowIndex}, 2)`).setNumberFormat('0.00"x"');

    dashSheet.getRange(totalRowIndex, 1, 1, 6)
      .setFontWeight('bold')
      .setBackground('#e8f0fe');
  }

  dashSheet.autoResizeColumns(1, 6);
}
