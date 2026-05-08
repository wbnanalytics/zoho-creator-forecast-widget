# Creator Forms Quick Setup

Use these exact form and field API names.

## Forecast_Submissions
Quarter, User_Email, User_Name, Department, Channel_Name, Brand, Submission_Status, Revision_Number, Submitted_At, Refill_Requested, Refill_Reason, Refill_Cooldown_Until, Uploaded_Excel_File, Total_Forecast_Qty, Total_Forecast_Value, Remarks, Last_Updated

## Forecast_Line_Items
Submission, SKU_Code, SKU_Name, Parent_SKU, Brand, Category, Sub_Category, Channel_SKU, Marketplace, DRR, M1_Forecast_Qty, M2_Forecast_Qty, M3_Forecast_Qty, Total_Forecast, ASP, Forecast_Value, Current_Inventory, In_Transit_Qty, Open_PO_Qty, Suggested_Procurement_Qty, Forecast_Notes, Last_Updated

## Forecast_Quarter_Master
Quarter_Key, Quarter_Name, Is_Active, Initiated_At, DRR_Upload_File, Channels_Found, Forecast_Start_Date, Forecast_End_Date, Submission_Deadline, Status, Notes, Last_Updated

## Forecast_Approval_Log
Submission, Action_Type, Action_By, Action_Date, Comments, Previous_Revision, New_Revision

## Forecast_Feature_Flags
Feature_Key, Is_Enabled, Description, Last_Updated

## Forecast_Announcements
Message, Is_Active, Banner_Style, Start_Date, End_Date
