The Interaction Status field on the Interaction object manages the process. To run the code, set the Interaction Status to “New.” This will run the Interaction process regardless if it is a new Interaction record or an existing one. When the code runs successfully, the Interaction Status will change to “Imported.” If something goes wrong during the process, the Interaction Status is changed to “Audit Required” and an error message is saved in the Audit Reason textbox.

|Status|Description|
|------|------|
|New|Used to run the Interaction process for that record. If the Interaction Status is still “New” after the record has been saved, something went wrong and the code never ran. See [Troubleshooting Tips](https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/wiki/Troubleshooting-Tips).|
|Imported|Everything processed successfully|
|Audit Required|The Interaction was created successfully, but the code hit an error and did not fully run. An error should be displayed in the Audit Reason field.|