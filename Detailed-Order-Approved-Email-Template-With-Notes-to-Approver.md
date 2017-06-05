New order approved message template for centers

In this tutorial, we will walk you through creating a message template that will have all the information you need for the order, including customer info and all the product dial and property values. 

**To start you need to create a new template.**
1.	Log into the uStore and click _Presets_.
2.	Click on _trigger setup_.
3.	Scroll down to the event “Order Approved” and select the trigger “Order Approved”
4.	Scroll to the bottom of the trigger to the section where you select the email template. Make sure you have selected (*) Order Submission in Customer App – Detailed, Then click on the _duplicate_ button.



5.	Name your new message template. Then click Save.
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
`exec('SELECT OP.OrderProductID as OrderProductID, PC.Name as ProductName, DC.FriendlyName as PropertyName, OPDV.DialValue as PropertyValue FROM OrderProduct OP JOIN Product P ON OP.ProductID = P.ProductID JOIN Product_Culture PC ON P.ProductID = PC.ProductID LEFT JOIN OrderProductDialValue OPDV ON OP.OrderProductID = OPDV.OrderProductID LEFT JOIN Dial_Culture DC ON OPDV.DialID = DC.DialID LEFT JOIN FieldOption_Culture FOC ON OPDV.FieldOptionID = FOC.FieldOptionID WHERE OP.IsDraft = 0 AND OP.OrderID = ' + @OrderId)`
7.	For the name enter: **ProductProperty**   (do not change, the name must be exact)
8.	Click Save.
9.	Click Add New again.
10.	Enter the same message template ID as before.
11.	Enter (copy and paste) the following SQL

`exec ('SELECT Ship_Name as MailStopName, Ship_Company as MailstopCompany, Ship_Phone as MailstopPhone, Ship_Add1 as Mailstop, Ship_Add2 as Mailstop2, Ship_City as MailStopCity, P1.Name as MailStopStateID, Ship_Zip as MailStopZip FROM DeliveryTentative dt LEFT JOIN Province P1 ON dt.[Ship_State] = P1.[ProvinceID] WHERE dt.OrderID = ' +@OrderID)`

12.	For the Name enter: Shipping (do not change, the name must be exact)
13.	Click Save.
14.	Click Add New again.
15.	Enter the same message template ID as before.
16.	Enter (copy and paste) the following SQL

`exec ('SELECT CustomerApprovalNote as ApprovalNotes FROM Orders o WHERE o.OrderId='+@OrderId)`

17.	For the Name enter: ApprovalNote (do not change, the name must be exact)

18.	Enter your message template ID into the search field and select the filter, then select Equal To.
19.	Find the SQL query named Order and select the Edit icon.  
20.	Replace the SQL with the following.
`exec('SELECT O.EncryptedOrderId, O.ClearingResult, CASE WHEN SCCC.Name IS NULL THEN CC.Name ELSE SCCC.Name END as PaymentMethod, Cy.Symbol as CurrencySymbol, Cn.CouponCode, CouponDiscountAmount = dbo.fn_GetFormattedPrice(O.CouponDiscountAmount, Cy.Symbol, CI.CurrencyPositivePattern, CI.CurrencyDecimalSeparator,CI.CurrencyDecimalDigits), FormatPattern = dbo.fn_GetFormattedPricePattern(Cy.Symbol, CI.CurrencyPositivePattern, CI.CurrencyDecimalSeparator,CI.CurrencyDecimalDigits), CI.CurrencyDecimalSeparator as DecimalSeparator, Bill_City as BillingAddressCity,Bill_Name as BillingName, Bill_Company as BillingCompany, Bill_State as BillingAddressState, Bill_Zip as BillingAddressZip, Bill_Add1 BillingAddress1, Bill_Add2 as BillingAddress2 , P1.Name as BillingAddressRegion ,C.Name as BillingAddressCountry FROM Orders O LEFT join ClearingConfig CC on CC.ClearingConfigId = O.PaymentMethodId LEFT outer join StoreClearingConfig SCC on SCC.ClearingConfigId = CC.ClearingConfigId and SCC.StoreId = '+@StoreID+' LEFT outer join StoreClearingConfig_Culture SCCC on SCCC.StoreClearingConfigId = SCC.StoreClearingConfigId and SCCC.CultureID = '+@CultureID+' LEFT outer join Coupon Cn ON Cn.CouponID = O.CouponID join CultureInfo CI ON CI.StoreID = O.StoreID AND BaseCultureId = '+@CultureId+'AND CI.StatusID = 1 join Currency Cy ON Cy.CurrencyId = CI.CurrencyId LEFT JOIN Province P1 ON O.[Bill_State] = P1.[ProvinceID] LEFT JOIN Country C ON O.Bill_Country = C.CountryID WHERE O.OrderId= '+@OrderId)`
21.	Click Save.
22.	Click Back to List.
Congratulations! You have made the changes to the SQL, you are half way done. Now to change the message template.
1.	You should be in the Presets / System setup menu. If not please navigate their now.
2.	Click on Message Template.
3.	Filter by your message template id and click Edit.
4.	Click on Edit Localized Text.
 
5.	Click on Edit again on the first culture.
 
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
          `<xsl:value-of select="//Sqls/Order/Row/EncryptedOrderId" />`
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
  `<br />`
  `<br />`
  `<strong>Notes to Approver:</strong> <xsl:value-of select="//Sqls/ApprovalNote/Row/ApprovalNotes" />`
  
  `<br />`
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
      `<table border="1" cellpadding="4" cellspacing="2" style="border-collapse: collapse;">`
        `<tbody>`
          `<tr style="background-color: #eeeeee;">`
            `<td>`
              `<br />`
              `<strong>Billing Details</strong>`
              `<br />`
            `</td>`
          `</tr>`
          `<tr>`
            `<td>`
              `<xsl:value-of select="//Sqls/Order/Row/BillingName" />`
              `<br />`
              `<xsl:value-of select="//Sqls/Order/Row/BillingCompany" />`
              `<br />`
              `<xsl:value-of select="//Sqls/Order/Row/BillingAddress1" />`
              `<br />`
              `<xsl:value-of select="//Sqls/Order/Row/BillingAddress2" />`
              `<br />`
              `<xsl:value-of select="//Sqls/Order/Row/BillingAddressCity" />`
              `<br />`
              `<xsl:value-of select="//Sqls/Order/Row/BillingAddressRegion" />`
              `<br />`
              `<xsl:value-of select="//Sqls/Order/Row/BillingAddressZip" />`
              `<br />`
            `</td>`
          `</tr>`
          `<tr style="background-color: #eeeeee;">`
            `<td>`
              `<br />`
              `<strong>Shipping Details</strong>`
              `<br />`
            `</td>`
          `</tr>`
          `<tr>`
            `<td>`
              `<br />`
              `<xsl:value-of select="//Sqls/Shipping/Row/MailStopName" />`
              `<br />`
              `<xsl:value-of select="//Sqls/Shipping/Row/Mailstop" />`
              `<br />`
              `<xsl:value-of select="//Sqls/Shipping/Row/Mailstop2" />`
              `<br />`
              `<xsl:value-of select="//Sqls/Shipping/Row/MailStopCity" />`
              `<br />`
              `<xsl:value-of select="//Sqls/Shipping/Row/MailStopStateID" />`
              `<br />`
              `<xsl:value-of select="//Sqls/Shipping/Row/MailStopZip" />`
              `<br />`
            `</td>`
          `</tr>`
        `</tbody>`
      `</table>`
      `<br />`
      `<b>Payment Details:</b>  <xsl:value-of select="//Sqls/Order/Row/PaymentMethod" />`
      `<br />`
      `<xsl:value-of select="//Sqls/Order/Row/ClearingResult/UserData/ThirdPartyOrderNumber" />`
      `<br />`
      `<xsl:if test="//Sqls/Order/Row/ClearingResult/UserData/PaymentDisplayString">`
        `<xsl:value-of select="//Sqls/Order/Row/ClearingResult/UserData/PaymentDisplayString" disable-output-escaping="yes" />`
        `<br />`
      `</xsl:if>`
      `<xsl:if test="//Sqls/Order/Row/ClearingResult/UserData/ThirdParty">Third Party: <xsl:value-of select="//Sqls/Order/Row/ClearingResult/UserData/ThirdParty" />`
        `<br />`
`PO number: <xsl:value-of select="//Sqls/Order/Row/ClearingResult/UserData/ThirdPartyOrderNumber" />`
        `<br />`
      `</xsl:if>`
      `<br />`
      `<br />`
      `<strong>Product Properties:</strong>`
      `<xsl:for-each select="//Sqls/ProductProperty/Row">`
        `<li>`
          `<xsl:value-of select="ProductName" /> - <xsl:value-of select="OrderProductID" />:  <xsl:value-of select="PropertyName" /> - <xsl:value-of select="PropertyValue" />`
        `</li>`
      `</xsl:for-each>`
      `<br />`
    `</xsl:template>`
  `</xsl:stylesheet>`

7.	Once replaced, click Save.
That is all, you should now have an email that you can send to your center when the order is placed that will contain all the information of the order.

