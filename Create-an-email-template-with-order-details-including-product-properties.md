In this tutorial, we will walk you through creating a message template that will have all the information you need for the order, including customer info and all the product dial and property values. 

To start you need to create a new template.
1.	Log into the uStore and click _Presets_.
2.	Click on _trigger setup_.
3.	Scroll down to the event “Order Submission in Customer Application” and select the trigger “Sending mail when an order submitted”
4.	Scroll to the bottom of the trigger, in the section where you select the email template. Make sure you have selected (*) Order Submission in Customer App – Detailed, Then click on the _duplicate_ button.
 
5.	Name your new message template. Then click _Save_.
6.	Once in the message template editor, click on the blue down arrows for Template Details.
7.	Write down the template ID.  
8.	Click _Save & Close_ and exit the template editor.
9.	Click _Save Rule_ to exit the Trigger.




You now have created a new template. It is time to make some changes so that the new template will pull the information that we want.
You will need to add some SQL queries to the message template SQL. This pulls the information from the database and makes it available to use in an email.
1.	In the uStore click _Presets_.
2.	Click _System Setup_.
3.	Click _Message Template SQL_.
4.	Click _Add New_.
5.	Enter the Message template Id that you wrote down.
6.	Enter (copy and paste) the following SQL.
`exec('SELECT DC.FriendlyName, OP.OrderProductID as OrderProductID, PC.Name as ProductName, DC.FriendlyName as PropertyName, case WHEN SUBSTRING (OPDV.DialValue , 0, 11) = ''<DateTime>'' THEN replace (SUBSTRING (replace (OPDV.DialValue, ''</FriendlyDisplay></DateTime>'', ''''), CHARINDEX (''<FriendlyDisplay>'', OPDV.DialValue), 1000) , ''<FriendlyDisplay>'', '''')  ELSE OPDV.DialValue END as PropertyValue FROM OrderProduct OP JOIN Product P ON OP.ProductID = P.ProductID JOIN Product_Culture PC ON P.ProductID = PC.ProductID LEFT JOIN OrderProductDialValue OPDV ON OP.OrderProductID = OPDV.OrderProductID LEFT JOIN Dial_Culture DC ON OPDV.DialID = DC.DialID LEFT JOIN FieldOption_Culture FOC ON OPDV.FieldOptionID = FOC.FieldOptionID WHERE OP.IsDraft = 0 and DC.FriendlyName not like ''%File Upload%'' AND OP.OrderID = ' + @OrderId )`
 

7.	For the name enter: **ProductProperty**   (do not change, the name must be exact)
8.	Click _Save_.
9.	Click _Add New_ again.
10.	Enter the same message template ID as before.
11.	Enter (copy and paste) the following SQL

`exec ('SELECT dt.Ship_Name as MailStopName, dt.Ship_Company as Mailstopcompany, op.OrderProductID as ProductID, dt.Ship_Add1 as Mailstop, dt.Ship_Add2 as Mailstop2, dt.Ship_City as MailStopCity, P1.Name as MailStopStateID, dt.Ship_Zip as MailStopZip FROM OrderProduct op `
`LEFT JOIN DeliveryItem di ON op.OrderProductID=di.OrderProductID`
`LEFT JOIN DeliveryTentative dt ON di.DeliveryTentativeID=dt.DeliveryTentativeID`
`INNER JOIN Province P1 ON dt.[Ship_State] = P1.[ProvinceID] `
`WHERE op.OrderID = ' +@OrderID)`

12.	For the Name enter: **Shipping** (do not change, the name must be exact)
13.	Click _Save_.
14.	Enter your message template ID into the search field and select the filter, then select Equal To.
15.	Find the SQL query named Order and select the Edit icon.  
16.	Replace the SQL with the following.
`exec('SELECT O.EncryptedOrderId, O.ClearingResult, CASE WHEN SCCC.Name IS NULL THEN CC.Name ELSE SCCC.Name END as PaymentMethod, Cy.Symbol as CurrencySymbol, Cn.CouponCode, CouponDiscountAmount = dbo.fn_GetFormattedPrice(O.CouponDiscountAmount, Cy.Symbol, CI.CurrencyPositivePattern, CI.CurrencyDecimalSeparator,CI.CurrencyDecimalDigits), FormatPattern = dbo.fn_GetFormattedPricePattern(Cy.Symbol, CI.CurrencyPositivePattern, CI.CurrencyDecimalSeparator,CI.CurrencyDecimalDigits), CI.CurrencyDecimalSeparator as DecimalSeparator, Bill_City as BillingAddressCity,Bill_Name as BillingName, Bill_Company as BillingCompany, Bill_State as BillingAddressState, Bill_Zip as BillingAddressZip, Bill_Add1 BillingAddress1, Bill_Add2 as BillingAddress2 , P1.Name as BillingAddressRegion ,C.Name as BillingAddressCountry FROM Orders O LEFT join ClearingConfig CC on CC.ClearingConfigId = O.PaymentMethodId LEFT outer join StoreClearingConfig SCC on SCC.ClearingConfigId = CC.ClearingConfigId and SCC.StoreId = '+@StoreID+' LEFT outer join StoreClearingConfig_Culture SCCC on SCCC.StoreClearingConfigId = SCC.StoreClearingConfigId and SCCC.CultureID = '+@CultureID+' LEFT outer join Coupon Cn ON Cn.CouponID = O.CouponID join CultureInfo CI ON CI.StoreID = O.StoreID AND BaseCultureId = '+@CultureId+'AND CI.StatusID = 1 join Currency Cy ON Cy.CurrencyId = CI.CurrencyId LEFT JOIN Province P1 ON O.[Bill_State] = P1.[ProvinceID] LEFT JOIN Country C ON O.Bill_Country = C.CountryID WHERE O.OrderId= '+@OrderId)`
17.	Click _Save_.
18.	Click _Back to List_.

Congratulations! You have made the changes to the SQL, you are half way done. Now to change the message template.
1.	You should be in the Presets / System setup menu. If not please navigate their now.
2.	Click on _Message Template_.
3.	Filter by your message template id and click _Edit_.
4.	Click on _Edit Localized Text_.
 
5.	Click on _Edit_ again on the first culture.
 
6.	Replace the Message body with the following. (Copy and paste. It is long make sure to get it all)
`<xsl:stylesheet version="1.0" xmlns:xsl="http://www.w3.org/1999/XSL/Transform">`
  `<xsl:output method="html" />`
  `<xsl:variable name="DownloadableCount" select="count(//Sqls/OrderProductList/Row[DownloadOutput!=''])" />`
  `<xsl:variable name="FormatPattern" select="//Sqls/Order/Row/FormatPattern" />`
  `<xsl:decimal-format name="DecimalFormat" decimal-separator="," grouping-separator="." />`
  `<xsl:template match="/">`
    `<br />`
`A new order has been placed`
`<br />`
    `<table border="1" cellpadding="4" cellspacing="2" style="border-collapse: collapse;">`
      `<tbody>`
        `<tr style="background-color: #eeeeee;">`
          `<td>`
            `<strong>Customer Details</strong>`
          `</td>`
        `</tr>`
        `<tr>`
          `<td>`
            `Order Number:`
            `<br />`
            `First Name:`
            `<br />`
            `Last Name:`
            `<br />`
            `Store:`
            `<br />`
            `Phone:`
            `<br />`
            `Email:`
            `<br />`
        `</td>`
        `<td>`
          `<strong>`
            `<xsl:value-of select="//Sqls/Order/Row/EncryptedOrderId" />`
          `</strong>`
          `<br />`
          `<xsl:value-of select="//Sqls/CustomerName/Row/FirstName" />`
          `<br />`
          `<xsl:value-of select="//Sqls/CustomerName/Row/LastName" />`
          `<br />`
          `<xsl:value-of select="//Sqls/StoreName/Row/StoreName" />`
          `<br />`
          `<xsl:value-of select="//Sqls/CustomerName/Row/PhoneNumber" />`
          `<br />`
          `<xsl:value-of select="//Sqls/CustomerName/Row/Email" />`
          `<br />`
        `</td>`
      `</tr>`
    `</tbody>`
  `</table>`
  `<br />`
`The product(s) ordered are: <br />`
  `<table border="1" cellpadding="4" cellspacing="2" style="border-collapse: collapse;">`
    `<tbody>`
      `<tr style="background-color: #eeeeee;">`
        `<td>Item #</td>`
        `<td>Product Name</td>`
        `<td>Quantity</td>`
        `<xsl:if test="//Sqls/Permission/Row/IsPriceAllowed = 'True'">`
          `<td>Total Price</td>`
        `</xsl:if>`
        `<xsl:if test="$DownloadableCount&gt;0 and normalize-space(//Sqls/StoreName/Row/LandingDomain)!=''">`
          `<td />`
        `</xsl:if>`
        `<xsl:if test="//Sqls/OrderProductList/Row/IsPack = 'True'">`
          `<td />`
        `</xsl:if>`
      `</tr>`
      `<xsl:for-each select="//Sqls/OrderProductList/Row">`
        `<tr>`
          `<td>`
            `<xsl:value-of select="OrderProductID" />`
          `</td>`
          `<td>`
            `<xsl:value-of select="Name" />`
          `</td>`
          `<td>`
            `<xsl:value-of select="TotalQuantity" />  <xsl:value-of select="ProductUnitName" />`
            `<xsl:if test="IsPack = 'True'">*</xsl:if>`
          `</td>`
          `<xsl:if test="//Sqls/Permission/Row/IsPriceAllowed = 'True'">`
            `<td>`
              `<xsl:value-of select="TotalPrice" />`
            `</td>`
          `</xsl:if>`
          `<xsl:if test="$DownloadableCount&gt;0 and normalize-space(//Sqls/StoreName/Row/LandingDomain)!=''">`
            `<td>`
              `<xsl:if test="DownloadOutput!=''">`
                `<xsl:element name="a">`
                  `<xsl:attribute name="href">http://<xsl:value-of select="//Sqls/StoreName/Row/LandingDomain" />/uStore/OrderDetails.aspx?StoreID=<xsl:value-of select="//StoreId" />&amp;EncOrderID=<xsl:value-of select="//Sqls/Order/Row/EncryptedOrderId" />`
                    `</xsl:attribute>Download</xsl:element>`
                  `</xsl:if>`
                `</td>`
              `</xsl:if>`
              `<xsl:if test="//Sqls/OrderProductList/Row/IsPack = 'True'">`
                `<td>`
                  `<xsl:if test="IsPack = 'True'">* <xsl:value-of select="ProductUnitConversionString" />`
                  `</xsl:if>`
                `</td>`
              `</xsl:if>`
            `</tr>`
          `</xsl:for-each>`
        `</tbody>`
      `</table>`
      `<xsl:if test="//Sqls/Permission/Row/IsPriceAllowed = 'True'">`
        `<br />`
        `<table border="1" cellpadding="4" cellspacing="2" style="border-collapse: collapse;">`
          `<tbody>`
            `<tr>`
              `<td style="background-color: #eeeeee;">Subtotal Price:</td>`
              `<td>`
                `<xsl:value-of select="//Sqls/OrderProductList/Row/OrderAmount" />`
              `</td>`
            `</tr>`
            `<xsl:if test="//Sqls/OrderSummary/Row/ShowDeliveryPrice = 'True'">`
              `<tr>`
                `<td style="background-color: #eeeeee;">Shipping and Handling:</td>`
                `<td>`
                  `<xsl:value-of select="//Sqls/OrderSummary/Row/DeliveryPriceFormatted" />`
                `</td>`
              `</tr>`
            `</xsl:if>`
            `<tr>`
              `<td style="background-color: #eeeeee;">Tax:</td>`
              `<td>`
                `<xsl:value-of select="//Sqls/OrderProductList/Row/TaxAmount" />`
              `</td>`
            `</tr>`
            `<xsl:if test="//Sqls/Order/Row/CouponCode != ''">`
              `<tr>`
                `<td style="background-color: #eeeeee;">Coupon # <xsl:value-of select="//Sqls/Order/Row/CouponCode" />:</td>`
                `<td>- <xsl:value-of select="//Sqls/Order/Row/CouponDiscountAmount" />`
                `</td>`
              `</tr>`
            `</xsl:if>`
            `<tr>`
              `<td style="background-color: #eeeeee;">Total Price:</td>`
              `<td>`
                `<xsl:value-of select="//Sqls/OrderProductList/Row/BillAmount" />`
              `</td>`
            `</tr>`
          `</tbody>`
        `</table>`
      `</xsl:if>`
      `<br />`
      `<br />`
      `<br />`
      `<b>Payment Details:</b>  <xsl:value-of select="//Sqls/Order/Row/PaymentMethod" />`
      `<br />`
      `<xsl:value-of select="//Sqls/Order/Row/ClearingResult" />`
      `<br />`
      `<br />`
      `<br />`
      `<strong>Billing Address</strong>`
      `<table border="1" cellpadding="4" cellspacing="2" style="border-collapse: collapse;">`
        `<tbody>`
          `<tr style="background-color: #eeeeee;">`
            `<td>`
            `Name`
            `</td>`
            `<td>`
            `Company`
            `</td>`
            `<td>`
            `Address`
            `</td>`
            `<td>`
            `Address 2`
            `</td>`
            `<td>`
            `City`
            `</td>`
            `<td>`
            `State`
            `</td>`
            `<td>`
            `Zip`
            `</td>`
          `</tr>`
          `<tr>`
            `<td>`
              `<xsl:value-of select="//Sqls/Order/Row/BillingName" />`
            `</td>`
            `<td>`
              `<xsl:value-of select="//Sqls/Order/Row/BillingCompany" />`
            `</td>`
            `<td>`
              `<xsl:value-of select="//Sqls/Order/Row/BillingAddress1" />`
            `</td>`
            `<td>`
              `<xsl:value-of select="//Sqls/Order/Row/BillingAddress2" />`
            `</td>`
            `<td>`
              `<xsl:value-of select="//Sqls/Order/Row/BillingAddressCity" />`
            `</td>`
            `<td>`
              `<xsl:value-of select="//Sqls/Order/Row/BillingAddressRegion" />`
            `</td>`
            `<td>`
              `<xsl:value-of select="//Sqls/Order/Row/BillingAddressZip" />`
            `</td>`
          `</tr>`
        `</tbody>`
      `</table>`
      `<br />`
      `<strong>Shipping Address(es)</strong> delivery method:<xsl:value-of select="//Sqls/DeliveryName/Row/ServiceName" />`
        `<br />`
        `<table border="1" cellpadding="4" cellspacing="2" style="border-collapse: collapse;">`
          `<tbody>`
            `<tr style="background-color: #eeeeee;">`
              `<td>Product ID</td>`
              `<td>Shipping Name</td>`
              `<td>Shipping Company</td>`
              `<td>Address 1</td>`
              `<td>Address 2</td>`
              `<td>City</td>`
              `<td>State</td>`
              `<td>Zip</td>`
            `</tr>`
            `<xsl:for-each select="//Sqls/Shipping/Row">`
              `<tr>`
                `<td>`
                  `<xsl:value-of select="ProductID" />`
                `</td>`
                `<td>`
                  `<xsl:value-of select="MailStopName" />`
                `</td>`
                `<td>`
                  `<xsl:value-of select="Mailstopcompany" />`
                `</td>`
                `<td>`
                  `<xsl:value-of select="Mailstop" />`
                `</td>`
                `<td>`
                  `<xsl:value-of select="Mailstop2" />`
                `</td>`
                `<td>`
                  `<xsl:value-of select="MailStopCity" />`
                `</td>`
                `<td>`
                  `<xsl:value-of select="MailStopStateID" />`
                `</td>`
                `<td>`
                  `<xsl:value-of select="MailStopZip" />`
                `</td>`
              `</tr>`
            `</xsl:for-each>`
          `</tbody>`
        `</table>`
        `<br />`
        `<br />`
        `<strong>Product Properties:</strong>`
        `<table border="1" cellpadding="4" cellspacing="2" style="border-collapse: collapse;">`
          `<tbody>`
           `<tr style="background-color: #eeeeee;">`
              `<td>`
            `Product Name`
            `</td>`
              `<td>`
            `Product ID`
            `</td>`
              `<td>`
            `Property and Dial Name`
            `</td>`
              `<td>`
            `Property Value`
            `</td>`
            `</tr>`
            `<xsl:for-each select="//Sqls/ProductProperty/Row">`
              `<tr>`
                `<td>`
                  `<xsl:value-of select="ProductName" />`
                `</td>`
                `<td>`
                  `<xsl:value-of select="OrderProductID" />`
                `</td>`
                `<td>`
                  `<xsl:value-of select="PropertyName" />`
                `</td>`
                `<td>`
                  `<xsl:value-of select="PropertyValue" />`
                `</td>`
              `</tr>`
            `</xsl:for-each>`
          `</tbody>`
        `</table>`
        `<br />`
      `</xsl:template>`
    `</xsl:stylesheet>`
7.	Once replaced, click _Save_.
That is all, you should now have an email that you can send to your center when the order is placed that will contain all the information of the order.
