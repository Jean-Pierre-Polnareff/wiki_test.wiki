FACS

JOBS

1. DW DAILY EXTRACTION

Script Tasks:

**Initialize - Confirm File locations -> ScriptMain.cs:
~~~csharp
      #region Help:  Introduction to the script task
/* The Script Task allows you to perform virtually any operation that can be accomplished in
 * a .Net application within the context of an Integration Services control flow. 
 * 
 * Expand the other regions which have "Help" prefixes for examples of specific ways to use
 * Integration Services features within this script task. */
#endregion


#region Namespaces
using System;
using System.Data;
using System.Data.SqlClient;
using System.Collections.Generic;
using System.IO;
using System.Text;
using System.Net.Mail;
using System.Diagnostics; 
using Microsoft.SqlServer.Dts.Runtime;
using System.Windows.Forms; 
#endregion

namespace ST_5514d1d31e7a4155a4df3ffc3296573b
{
    /// <summary>
    /// ScriptMain is the entry point class of the script.  Do not change the name, attributes,
    /// or parent of this class.
    /// </summary>
	[Microsoft.SqlServer.Dts.Tasks.ScriptTask.SSISScriptTaskEntryPointAttribute]
	public partial class ScriptMain : Microsoft.SqlServer.Dts.Tasks.ScriptTask.VSTARTScriptObjectModelBase
	{
        #region Help:  Using Integration Services variables and parameters in a script
        /* To use a variable in this script, first ensure that the variable has been added to 
         * either the list contained in the ReadOnlyVariables property or the list contained in 
         * the ReadWriteVariables property of this script task, according to whether or not your
         * code needs to write to the variable.  To add the variable, save this script, close this instance of
         * Visual Studio, and update the ReadOnlyVariables and 
         * ReadWriteVariables properties in the Script Transformation Editor window.
         * To use a parameter in this script, follow the same steps. Parameters are always read-only.
         * 
         * Example of reading from a variable:
         *  DateTime startTime = (DateTime) Dts.Variables["System::StartTime"].Value;
         * 
         * Example of writing to a variable:
         *  Dts.Variables["User::myStringVariable"].Value = "new value";
         * 
         * Example of reading from a package parameter:
         *  int batchId = (int) Dts.Variables["$Package::batchId"].Value;
         *  
         * Example of reading from a project parameter:
         *  int batchId = (int) Dts.Variables["$Project::batchId"].Value;
         * 
         * Example of reading from a sensitive project parameter:
         *  int batchId = (int) Dts.Variables["$Project::batchId"].GetSensitiveValue();
         * */

        #endregion

        #region Help:  Firing Integration Services events from a script
        /* This script task can fire events for logging purposes.
         * 
         * Example of firing an error event:
         *  Dts.Events.FireError(18, "Process Values", "Bad value", "", 0);
         * 
         * Example of firing an information event:
         *  Dts.Events.FireInformation(3, "Process Values", "Processing has started", "", 0, ref fireAgain)
         * 
         * Example of firing a warning event:
         *  Dts.Events.FireWarning(14, "Process Values", "No values received for input", "", 0);
         * */
        #endregion

        #region Help:  Using Integration Services connection managers in a script
        /* Some types of connection managers can be used in this script task.  See the topic 
         * "Working with Connection Managers Programatically" for details.
         * 
         * Example of using an ADO.Net connection manager:
         *  object rawConnection = Dts.Connections["Sales DB"].AcquireConnection(Dts.Transaction);
         *  SqlConnection myADONETConnection = (SqlConnection)rawConnection;
         *  //Use the connection in some code here, then release the connection
         *  Dts.Connections["Sales DB"].ReleaseConnection(rawConnection);
         *
         * Example of using a File connection manager
         *  object rawConnection = Dts.Connections["Prices.zip"].AcquireConnection(Dts.Transaction);
         *  string filePath = (string)rawConnection;
         *  //Use the connection in some code here, then release the connection
         *  Dts.Connections["Prices.zip"].ReleaseConnection(rawConnection);
         * */
        #endregion


        /// <summary>
        /// This method is called when this script task executes in the control flow.
        /// Before returning from this method, set the value of Dts.TaskResult to indicate success or failure.
        /// To open Help, press F1.
        /// </summary> 
        public void Main()
        {
            //System::TaskName,User::ArchiveFolder,User::bReplay,User::nDays,System::PackageName,User::QueueFolder,User::SourceFolder
            bool bReplay = (bool) Dts.Variables["User::bReplay"].Value; 
            int nDays = (int)Dts.Variables["User::nDays"].Value;
            string sourceFolder = Dts.Variables["User::SourceFolder"].Value.ToString();
            string sourceFolderAlt = Dts.Variables["User::SourceFolderAlt"].Value.ToString();
            string mailIP = Dts.Variables["User::mailIP"].Value.ToString();
            string queueFolder = Dts.Variables["User::QueueFolder"].Value.ToString();
            string archiveFolder = Dts.Variables["User::ArchiveFolder"].Value.ToString();
             
            // 1. confirm source is accessible 
            if (!Directory.Exists(sourceFolder))
            {
                // exec net use 
                string output = CmdExec("net use");
                string status = CmdExec("net use " + sourceFolder.Replace(@"\", string.Empty));

                // send an email 
                SendMail("DFW - Source Folder doesn't exist", 
                    sourceFolder +
                            " source folder is not accessible. Check files  accessibility. <br/><br/>Package: " + 
                            Dts.Variables["System::PackageName"].Value.ToString() + "; <br/><br/>Task: " + 
                            Dts.Variables["System::TaskName"].Value.ToString() + "; <br/><br/>net use (result): <br/>" + 
                            output.Replace("OK  ","<br/>OK  ") + 
                            "<br/>Retry: " + status, mailIP, MailPriority.High);

                // retry with alternative path 
                if (!Directory.Exists(sourceFolderAlt))
                {
                    SendMail("DFW - Alternative (UNC path) Source Folder is not accessible",
                    sourceFolderAlt +
                           " source (UNC path) folder is not accessible. Check files accessibility. <br/><br/>Package: " +
                           Dts.Variables["System::PackageName"].Value.ToString() + "; <br/><br/>Task: " +
                           Dts.Variables["System::TaskName"].Value.ToString() + "; <br/><br/>Alternative Path: " + sourceFolderAlt, mailIP, MailPriority.High);
                }
                else
                {
                    SendMail("DFW - Alternative (UNC path) Source Folder is used",
                    sourceFolderAlt +
                           " source (UNC path) folder is used due to shared folder inaccessibility.  <br/><br/>Package: " +
                           Dts.Variables["System::PackageName"].Value.ToString() + "; <br/><br/>Task: " +
                           Dts.Variables["System::TaskName"].Value.ToString() + "; <br/><br/>Alternative Path: " + sourceFolderAlt, mailIP, MailPriority.High); 
                }
                Dts.Variables["User::bFilesExist"].Value = false;
                return;
            }
             
            // 2. confirm destination queue and archive folders exist
            string[] aQueueFolder = queueFolder.Split(@"\".ToCharArray());
            StringBuilder sb = new StringBuilder();
            foreach (string a in aQueueFolder)
            {
                if (a == String.Empty)
                    continue;

                sb.Append(a);
                sb.Append(@"\");
                if (!Directory.Exists(sb.ToString()))
                {
                    Directory.CreateDirectory(sb.ToString());
                }
            }

            string[] aArchiveFolder = archiveFolder.Split(@"\".ToCharArray());
            sb = new StringBuilder();
            foreach (string a in aArchiveFolder)
            {
                if (a == String.Empty)
                    continue;

                sb.Append(a);
                sb.Append(@"\");
                if (!Directory.Exists(sb.ToString()))
                {
                    Directory.CreateDirectory(sb.ToString());
                }
            }

            bool bNoErrors = true;

            // MOVE FILES DIRECTLY FROM NORTHLAND AND SKIP THE REST OF THE CODE ON SUCCESS 
            StringBuilder sbMsg = new StringBuilder();
            try
            {
                // AUDIT.TXT
                if (File.Exists(@"\\msfacs\DW\AUDIT.TXT"))
                {
                    if (File.Exists(queueFolder.Trim() + "AUDIT.TXT"))
                    {
                        sbMsg.Append("File already exist: " + queueFolder.Trim() + "AUDIT.TXT").AppendLine().Append("<br>");
                    }
                    else
                    {
                        File.Move(@"\\msfacs\DW\AUDIT.TXT", queueFolder.Trim() + "AUDIT.TXT");
                        Dts.Connections["AUDIT.TXT"].ConnectionString = queueFolder.Trim() + "AUDIT.TXT";
                        sbMsg.Append("File copied -> (Source:" + @"\\msfacs\DW\AUDIT.TXT); (Destination:" + Dts.Connections["AUDIT.TXT"].ConnectionString + ")").AppendLine().Append("<br>");
                    }
                }
                else
                {
                    sbMsg.Append("File missing: " + @"\\msfacs\DW\AUDIT.TXT").AppendLine().Append("<br>");
                }

                // CTRUST.TXT
                if (File.Exists(@"\\msfacs\DW\CTRUST.TXT"))
                {
                    if (File.Exists(queueFolder.Trim() + "CTRUST.TXT"))
                    {
                        sbMsg.Append("File already exist: " + queueFolder.Trim() + "CTRUST.TXT").AppendLine().Append("<br>");
                    }
                    else
                    {
                        File.Move(@"\\msfacs\DW\CTRUST.TXT", queueFolder.Trim() + "CTRUST.TXT");
                        Dts.Connections["CTRUST.TXT"].ConnectionString = queueFolder.Trim() + "CTRUST.TXT";
                        sbMsg.Append("File copied -> (Source:" + @"\\msfacs\DW\CTRUST.TXT); (Destination:" + Dts.Connections["CTRUST.TXT"].ConnectionString + ")").AppendLine().Append("<br>");
                    }
                }
                else
                {
                    sbMsg.Append("File missing: " + @"\\msfacs\DW\CTRUST.TXT").AppendLine().Append("<br>");
                }

                // DWLET.TXT
                if (File.Exists(@"\\msfacs\DW\DWLET.TXT"))
                {
                    if (File.Exists(queueFolder.Trim() + "DWLET.TXT"))
                    {
                        sbMsg.Append("File already exist: " + queueFolder.Trim() + "DWLET.TXT").AppendLine().Append("<br>");
                    }
                    else
                    {
                        File.Move(@"\\msfacs\DW\DWLET.TXT", queueFolder.Trim() + "DWLET.TXT");
                        Dts.Connections["DWLET.TXT"].ConnectionString = queueFolder.Trim() + "DWLET.TXT";
                        sbMsg.Append("File copied -> (Source:" + @"\\msfacs\DW\DWLET.TXT); (Destination:" + Dts.Connections["DWLET.TXT"].ConnectionString + ")").AppendLine().Append("<br>");
                    }
                }
                else
                {
                    sbMsg.Append("File missing: " + @"\\msfacs\DW\DWLET.TXT").AppendLine().Append("<br>");
                }

                // DWUSER.TXT
                if (File.Exists(@"\\msfacs\DW\DWUSER.TXT"))
                {
                    if (File.Exists(queueFolder.Trim() + "DWUSER.TXT"))
                    {
                        sbMsg.Append("File already exist: " + queueFolder.Trim() + "DWUSER.TXT").AppendLine().Append("<br>");
                    }
                    else
                    {
                        File.Move(@"\\msfacs\DW\DWUSER.TXT", queueFolder.Trim() + "DWUSER.TXT");
                        Dts.Connections["DWUSER.TXT"].ConnectionString = queueFolder.Trim() + "DWUSER.TXT";
                        sbMsg.Append("File copied -> (Source:" + @"\\msfacs\DW\DWUSER.TXT); (Destination:" + Dts.Connections["DWUSER.TXT"].ConnectionString + ")").AppendLine().Append("<br>");
                    }
                }
                else
                {
                    sbMsg.Append("File missing: " + @"\\msfacs\DW\DWUSER.TXT").AppendLine().Append("<br>");
                }

                // ACCTPD.TXT
                if (File.Exists(@"\\msfacs\DW\ACCTPD.TXT"))
                {
                    if (File.Exists(queueFolder.Trim() + "ACCTPD.TXT"))
                    {
                        sbMsg.Append("File already exist: " + queueFolder.Trim() + "ACCTPD.TXT").AppendLine().Append("<br>");
                    }
                    else
                    {
                        File.Move(@"\\msfacs\DW\ACCTPD.TXT", queueFolder.Trim() + "ACCTPD.TXT");
                        Dts.Connections["ACCTPD.TXT"].ConnectionString = queueFolder.Trim() + "ACCTPD.TXT";
                        sbMsg.Append("File copied -> (Source:" + @"\\msfacs\DW\ACCTPD.TXT); (Destination:" + Dts.Connections["ACCTPD.TXT"].ConnectionString + ")").AppendLine().Append("<br>");
                    }
                }
                else
                {
                    sbMsg.Append("File missing: " + @"\\msfacs\DW\ACCTPD.TXT").AppendLine().Append("<br>");
                }

                // CONT.TXT
                if (File.Exists(@"\\msfacs\DW\CONT.TXT"))
                {
                    if (File.Exists(queueFolder.Trim() + "CONT.TXT"))
                    {
                        sbMsg.Append("File already exist: " + queueFolder.Trim() + "CONT.TXT").AppendLine().Append("<br>");
                    }
                    else
                    {
                        File.Move(@"\\msfacs\DW\CONT.TXT", queueFolder.Trim() + "CONT.TXT");
                        Dts.Connections["CONT.TXT"].ConnectionString = queueFolder.Trim() + "CONT.TXT";
                        sbMsg.Append("File copied -> (Source:" + @"\\msfacs\DW\CONT.TXT); (Destination:" + Dts.Connections["CONT.TXT"].ConnectionString + ")").AppendLine().Append("<br>");
                    }
                }
                else
                {
                    sbMsg.Append("File missing: " + @"\\msfacs\DW\CONT.TXT").AppendLine().Append("<br>");
                }

                // DAYPAY.TXT
                if (File.Exists(@"\\msfacs\DW\CallandDayPay\DAYPAY.TXT"))
                {
                    if (File.Exists(queueFolder.Trim() + @"CallandDayPay\DAYPAY.TXT"))
                    {
                        sbMsg.Append("File already exist: " + queueFolder.Trim() + @"CallandDayPay\DAYPAY.TXT").AppendLine().Append("<br>");
                    }
                    else
                    {
                        File.Move(@"\\msfacs\DW\CallandDayPay\DAYPAY.TXT", queueFolder.Trim() + @"DAYPAY.TXT");
                        Dts.Connections["DAYPAY.TXT"].ConnectionString = queueFolder.Trim() + @"DAYPAY.TXT";
                        sbMsg.Append("File copied -> (Source:" + @"\\msfacs\DW\CallandDayPay\DAYPAY.TXT); (Destination:" + Dts.Connections["DAYPAY.TXT"].ConnectionString + ")").AppendLine().Append("<br>");
                    }
                }
                else
                {
                    sbMsg.Append("File missing: " + @"\\msfacs\DW\CallandDayPay\DAYPAY.TXT").AppendLine().Append("<br>");
                }

                // DWCALL.TXT
                if (File.Exists(@"\\msfacs\DW\CallandDayPay\DWCALL.TXT"))
                {
                    if (File.Exists(queueFolder.Trim() + @"CallandDayPay\DWCALL.TXT"))
                    {
                        sbMsg.Append("File already exist: " + queueFolder.Trim() + @"CallandDayPay\DWCALL.TXT").AppendLine().Append("<br>");
                    }
                    else
                    {
                        File.Move(@"\\msfacs\DW\CallandDayPay\DWCALL.TXT", queueFolder.Trim() + @"DWCALL.TXT");
                        Dts.Connections["DWCALL.TXT"].ConnectionString = queueFolder.Trim() + @"DWCALL.TXT";
                        sbMsg.Append("File copied -> (Source:" + @"\\msfacs\DW\CallandDayPay\DWCALL.TXT); (Destination:" + Dts.Connections["DWCALL.TXT"].ConnectionString + ")").AppendLine().Append("<br>");
                    }
                }
                else
                {
                    sbMsg.Append("File missing: " + @"\\msfacs\DW\CallandDayPay\DWCALL.TXT").AppendLine().Append("<br>");
                }
            }
            catch (Exception ex)
            {
                sbMsg.Append(ex.Message).AppendLine().Append("<br>");
                bNoErrors = false;
            }

            SendMail("DFW - DW_Daily_Update file transfer results ",
                                                        sbMsg.ToString(),
                                                        mailIP, 
                                                        MailPriority.Normal);
            
            string fileLocation = String.Empty;

            if (sbMsg.Length > 0 && bNoErrors == false)
            {

                //bool bFilesExist = true;
                string sqlCmd = "SELECT fl.FileName, " +
                @"md.DriveLocation + CASE WHEN fl.path IS NOT NULL THEN '\' + fl.path ELSE '' END DriveLocation, " +
                @"md.DriveLetter, " +
                @"md.Alias + CASE WHEN fl.path IS NOT NULL THEN '\' + fl.path ELSE '' END Alias, " +
                @"fl.path, " +
                @"md.DriveLetter + ':\' + CASE WHEN fl.path IS NOT NULL THEN fl.path + '\' ELSE '' END + fl.FileName file_location, " +
                @"md_alt.DriveLocation + CASE WHEN fl.path IS NOT NULL THEN '\' + fl.path ELSE '' END  AltDriveLocation, " +
                @"md_alt.DriveLetter AltDriveLetter, " +
                @"md_alt.Alias + CASE WHEN fl.path IS NOT NULL THEN '\' + fl.path ELSE '' END AltAlias,  " +
                @"md_alt.DriveLetter + ':\' + CASE WHEN fl.path IS NOT NULL THEN fl.path + '\' ELSE '' END + CASE WHEN day(getdate()) > 9 THEN FORMAT(GETDATE(), 'M_dd_yyyy_DATA') ELSE FORMAT(GETDATE(), 'M_d_yyyy_DATA') + '\' END archive_folder, " +
                @"md_alt.DriveLetter + ':\' + CASE WHEN fl.path IS NOT NULL THEN fl.path + '\' ELSE '' END + CASE WHEN day(getdate()) > 9 THEN FORMAT(DATEADD(dd,-1,GETDATE()), 'M_dd_yyyy_DATA') ELSE FORMAT(DATEADD(dd,-1,GETDATE()), 'M_d_yyyy_DATA') + '\' END  archive_folder_history, " +
                @"CASE WHEN day(getdate()) > 9 THEN FORMAT(DATEADD(dd,0,GETDATE()), 'M_dd_yyyy_DATA') ELSE FORMAT(DATEADD(dd,0,GETDATE()), 'M_d_yyyy_DATA') + '\' END AltFolder, " +
                @"CASE WHEN day(getdate()) > 9 THEN FORMAT(DATEADD(dd,-1,GETDATE()), 'M_dd_yyyy_DATA') ELSE FORMAT(DATEADD(dd,-1,GETDATE()), 'M_d_yyyy_DATA') + '\' END AltFolderHistory " +
                "FROM [ETLFileLookup] fl JOIN ETLMappedDrive md on md.KeyETLMappedDrive = fl.KeyETLMappedDrive JOIN ETLMappedDrive md_alt on md_alt.KeyETLMappedDrive = fl.KeyETLMappedDriveAlt";

                object mstrConn = Dts.Connections["DW_MSTR_DM"].AcquireConnection(Dts.Transaction);
                using (SqlConnection masterConn = mstrConn as SqlConnection)
                {
                    using (SqlCommand masterCmd = new SqlCommand(sqlCmd, masterConn))
                    {
                        SqlDataReader reader = masterCmd.ExecuteReader();
                        while (reader.Read())
                        {
                            if (bReplay == true)
                            {
                                // the files need to be pulled from history folder 
                                // use nDays 
                                if (Directory.Exists(reader["AltDriveLocation"].ToString() + @"\" + DateTime.Today.AddDays(nDays).ToString("M_d_yyyy", null) + "_DATA"))
                                {
                                    // copy file 
                                    File.Copy(reader["AltDriveLocation"].ToString() + @"\" + DateTime.Today.AddDays(nDays).ToString("M_d_yyyy", null) + "_DATA" + @"\" + reader["fileName"].ToString().Trim(),
                                        queueFolder.Trim() + reader["fileName"].ToString().Trim(),
                                        true);
                                    Dts.Connections[reader["fileName"].ToString()].ConnectionString = queueFolder.Trim() + reader["fileName"].ToString().Trim();
                                }
                                else
                                {
                                    Dts.Variables["User::bFilesExist"].Value = false;
                                    SendMail("DFW - " + reader["fileName"] + " is not found - (ON REPLAY) ",
                                                        reader["fileName"] + " is not found (REPLAY MODE); " +
                                                        "<br> Source Folder: " + sourceFolder +
                                                        "<br> Source Folder Alternative: " + sourceFolderAlt +
                                                        "<br> Queue Folder: " + queueFolder +
                                                        "<br> Archive Folder: " + archiveFolder +
                                                        "<br> ---------------------------------------------</br>" +
                                                        "<br> File Name: " + reader["fileName"].ToString() +
                                                        "<br> File Location: " + reader["file_location"].ToString() +
                                                        "<br> Alternative Drive Location: " + reader["AltDriveLocation"].ToString() +
                                                        "<br> Archive Folder: " + reader["archive_folder"].ToString() +
                                                        "<br> Archive Folder History: " + reader["archive_folder_history"].ToString() +
                                                        "<br> Alternative Folder: " + reader["AltFolder"].ToString() +
                                                        "<br> Alternative Folder History: " + reader["AltFolderHistory"].ToString(),
                                                        mailIP, 
                                                        MailPriority.High);

                                    Dts.Log(reader["fileName"] + " is not found", -1, null);
                                    Dts.TaskResult = (int)ScriptResults.Failure;
                                    return;
                                }
                            }
                            else
                            {
                                // check prime location 
                                fileLocation = reader["file_location"].ToString().Trim();
                                if (File.Exists(fileLocation))
                                {
                                    // copy to queue folder and set file location to queue 
                                    File.Copy(fileLocation, queueFolder + reader["fileName"].ToString().Trim(),
                                        true);
                                    Dts.Connections[reader["fileName"].ToString()].ConnectionString = queueFolder.Trim() + reader["fileName"].ToString().Trim();
                                }
                                else
                                {
                                    // check archive location 
                                    fileLocation = reader["archive_folder"].ToString().Trim() + @"\" + reader["fileName"].ToString().Trim();
                                    if (File.Exists(fileLocation))
                                    {
                                        // copy to queue folder and set file location to queue 
                                        File.Copy(fileLocation, queueFolder + reader["fileName"].ToString().Trim(),
                                            true);
                                        Dts.Connections[reader["fileName"].ToString()].ConnectionString = queueFolder.Trim() + reader["fileName"].ToString().Trim();
                                    }
                                    else
                                    {
                                        // check archive history 
                                        fileLocation = reader["archive_folder_history"].ToString().Trim() + @"\" + reader["fileName"].ToString().Trim();
                                        if (File.Exists(fileLocation))
                                        {
                                            // copy to queue folder and set file location to queue 
                                            File.Copy(fileLocation, queueFolder + reader["fileName"].ToString().Trim(),
                                                true);
                                            Dts.Connections[reader["fileName"].ToString()].ConnectionString = queueFolder.Trim() + reader["fileName"].ToString().Trim();
                                        }
                                        else
                                        {
                                            // check archive history 
                                            fileLocation = reader["AltDriveLocation"].ToString() + @"\" + reader["AltFolder"].ToString().Trim() + @"\" + reader["fileName"].ToString().Trim();
                                            if (File.Exists(fileLocation))
                                            {
                                                // copy to queue folder and set file location to queue 
                                                File.Copy(fileLocation, queueFolder + reader["fileName"].ToString().Trim(),
                                                    true);
                                                Dts.Connections[reader["fileName"].ToString()].ConnectionString = queueFolder.Trim() + reader["fileName"].ToString().Trim();
                                            }
                                            else
                                            {
                                                // check archive history 
                                                fileLocation = reader["AltDriveLocation"].ToString() +  @"\" + reader["AltFolderHistory"].ToString().Trim() + @"\" + reader["fileName"].ToString().Trim();
                                                if (File.Exists(fileLocation))
                                                {
                                                    // copy to queue folder and set file location to queue 
                                                    File.Copy(fileLocation, queueFolder + reader["fileName"].ToString().Trim(),
                                                        true);
                                                    Dts.Connections[reader["fileName"].ToString()].ConnectionString = queueFolder.Trim() + reader["fileName"].ToString().Trim();
                                                }
                                                else
                                                {
                                                    Dts.Variables["User::bFilesExist"].Value = false;
                                                    SendMail("DFW - " + reader["fileName"] + " is not found",
                                                        reader["fileName"] + " is not found; " +
                                                        "<br> Source Folder: " + sourceFolder +
                                                        "<br> Source Folder Alternative: " + sourceFolderAlt +
                                                        "<br> Queue Folder: " + queueFolder +
                                                        "<br> Archive Folder: " + archiveFolder +
                                                        "<br> ---------------------------------------------</br>" +
                                                        "<br> File Name: " + reader["fileName"].ToString() +
                                                        "<br> File Location: " + reader["file_location"].ToString() +
                                                        "<br> Alternative Drive Location: " + reader["AltDriveLocation"].ToString() +
                                                        "<br> Archive Folder: " + reader["archive_folder"].ToString() +
                                                        "<br> Archive Folder History: " + reader["archive_folder_history"].ToString() +
                                                        "<br> Alternative Folder: " + reader["AltFolder"].ToString() +
                                                        "<br> Alternative Folder History: " + reader["AltFolderHistory"].ToString(),
                                                        mailIP, 
                                                        MailPriority.High);
                                                    Dts.Log(reader["fileName"] + " is not found", -1, null);
                                                }
                                            }
                                        }
                                    }
                                }
                            }
                        }
                        masterConn.Close();
                        Dts.Connections["DW_MSTR_DM"].ReleaseConnection(mstrConn);
                    }
                }
            }

            if (string.Compare(Dts.Variables["User::bFilesExist"].Value.ToString(), "true", true) == 0)
                Dts.TaskResult = (int)ScriptResults.Success;
            else 
                Dts.TaskResult = (int)ScriptResults.Failure;
		}

        private void SendMail(string subject, string body, string smtpClient, MailPriority priority)
        {
            MailMessage mail = new MailMessage();
            SmtpClient SmtpServer = new SmtpClient(smtpClient);

            mail.From = new MailAddress("dw@radiusgs.com");
            mail.To.Add("dw@radiusgs.com");
            mail.Subject = subject;
            mail.Body = body;
            mail.IsBodyHtml = true;
            mail.Priority = priority;
            SmtpServer.Port = 25;
            SmtpServer.EnableSsl = false;

            SmtpServer.Send(mail);
        }

        private string CmdExec(string cmd)
        {
            string output = string.Empty;
            string error = string.Empty;
            ProcessStartInfo psi =
                    new ProcessStartInfo(@"cmd.exe");
            psi.Arguments = " /c " + cmd;
            psi.RedirectStandardOutput = true;
            psi.WindowStyle = ProcessWindowStyle.Hidden;
            psi.UseShellExecute = false;
            Process proc = Process.Start(psi); ////
            StreamReader myOutput = proc.StandardOutput;
            proc.WaitForExit(2000);
            if (proc.HasExited)
            {
                output = myOutput.ReadToEnd();
            }
            return output;
        }

        #region ScriptResults declaration
        /// <summary>
        /// This enum provides a convenient shorthand within the scope of this class for setting the
        /// result of the script.
        /// 
        /// This code was generated automatically.
        /// </summary>
        enum ScriptResults
        {
            Success = Microsoft.SqlServer.Dts.Runtime.DTSExecResult.Success,
            Failure = Microsoft.SqlServer.Dts.Runtime.DTSExecResult.Failure
        };
        #endregion

	}
}
~~~


**Raise Error -> ScriptMain.cs:
~~~csharp
#region Help:  Introduction to the script task
/* The Script Task allows you to perform virtually any operation that can be accomplished in
 * a .Net application within the context of an Integration Services control flow. 
 * 
 * Expand the other regions which have "Help" prefixes for examples of specific ways to use
 * Integration Services features within this script task. */
#endregion


#region Namespaces
using System;
using System.Data;
using Microsoft.SqlServer.Dts.Runtime;
using System.Windows.Forms;
#endregion

namespace ST_85a62a3c1a994e76adfce1e09dd23edd
{
    /// <summary>
    /// ScriptMain is the entry point class of the script.  Do not change the name, attributes,
    /// or parent of this class.
    /// </summary>
	[Microsoft.SqlServer.Dts.Tasks.ScriptTask.SSISScriptTaskEntryPointAttribute]
	public partial class ScriptMain : Microsoft.SqlServer.Dts.Tasks.ScriptTask.VSTARTScriptObjectModelBase
	{
        #region Help:  Using Integration Services variables and parameters in a script
        /* To use a variable in this script, first ensure that the variable has been added to 
         * either the list contained in the ReadOnlyVariables property or the list contained in 
         * the ReadWriteVariables property of this script task, according to whether or not your
         * code needs to write to the variable.  To add the variable, save this script, close this instance of
         * Visual Studio, and update the ReadOnlyVariables and 
         * ReadWriteVariables properties in the Script Transformation Editor window.
         * To use a parameter in this script, follow the same steps. Parameters are always read-only.
         * 
         * Example of reading from a variable:
         *  DateTime startTime = (DateTime) Dts.Variables["System::StartTime"].Value;
         * 
         * Example of writing to a variable:
         *  Dts.Variables["User::myStringVariable"].Value = "new value";
         * 
         * Example of reading from a package parameter:
         *  int batchId = (int) Dts.Variables["$Package::batchId"].Value;
         *  
         * Example of reading from a project parameter:
         *  int batchId = (int) Dts.Variables["$Project::batchId"].Value;
         * 
         * Example of reading from a sensitive project parameter:
         *  int batchId = (int) Dts.Variables["$Project::batchId"].GetSensitiveValue();
         * */

        #endregion

        #region Help:  Firing Integration Services events from a script
        /* This script task can fire events for logging purposes.
         * 
         * Example of firing an error event:
         *  Dts.Events.FireError(18, "Process Values", "Bad value", "", 0);
         * 
         * Example of firing an information event:
         *  Dts.Events.FireInformation(3, "Process Values", "Processing has started", "", 0, ref fireAgain)
         * 
         * Example of firing a warning event:
         *  Dts.Events.FireWarning(14, "Process Values", "No values received for input", "", 0);
         * */
        #endregion

        #region Help:  Using Integration Services connection managers in a script
        /* Some types of connection managers can be used in this script task.  See the topic 
         * "Working with Connection Managers Programatically" for details.
         * 
         * Example of using an ADO.Net connection manager:
         *  object rawConnection = Dts.Connections["Sales DB"].AcquireConnection(Dts.Transaction);
         *  SqlConnection myADONETConnection = (SqlConnection)rawConnection;
         *  //Use the connection in some code here, then release the connection
         *  Dts.Connections["Sales DB"].ReleaseConnection(rawConnection);
         *
         * Example of using a File connection manager
         *  object rawConnection = Dts.Connections["Prices.zip"].AcquireConnection(Dts.Transaction);
         *  string filePath = (string)rawConnection;
         *  //Use the connection in some code here, then release the connection
         *  Dts.Connections["Prices.zip"].ReleaseConnection(rawConnection);
         * */
        #endregion


		/// <summary>
        /// This method is called when this script task executes in the control flow.
        /// Before returning from this method, set the value of Dts.TaskResult to indicate success or failure.
        /// To open Help, press F1.
        /// </summary>
		public void Main()
		{
			// raise error
			Dts.TaskResult = (int)ScriptResults.Failure;
		}

        #region ScriptResults declaration
        /// <summary>
        /// This enum provides a convenient shorthand within the scope of this class for setting the
        /// result of the script.
        /// 
        /// This code was generated automatically.
        /// </summary>
        enum ScriptResults
        {
            Success = Microsoft.SqlServer.Dts.Runtime.DTSExecResult.Success,
            Failure = Microsoft.SqlServer.Dts.Runtime.DTSExecResult.Failure
        };
        #endregion

	}
}
~~~


**Archive Processed Files -> ScriptMain.cs:
~~~csharp
    #region Help:  Introduction to the script task
/* The Script Task allows you to perform virtually any operation that can be accomplished in
 * a .Net application within the context of an Integration Services control flow. 
 * 
 * Expand the other regions which have "Help" prefixes for examples of specific ways to use
 * Integration Services features within this script task. */
#endregion


#region Namespaces
using System;
using System.Data;
using System.Data.SqlClient;
using System.Collections.Generic;
using System.IO;
using System.Text;
using Microsoft.SqlServer.Dts.Runtime;
using System.Windows.Forms; 
#endregion

namespace ST_5514d1d31e7a4155a4df3ffc3296573b
{
    /// <summary>
    /// ScriptMain is the entry point class of the script.  Do not change the name, attributes,
    /// or parent of this class.
    /// </summary>
	[Microsoft.SqlServer.Dts.Tasks.ScriptTask.SSISScriptTaskEntryPointAttribute]
	public partial class ScriptMain : Microsoft.SqlServer.Dts.Tasks.ScriptTask.VSTARTScriptObjectModelBase
	{
        #region Help:  Using Integration Services variables and parameters in a script
        /* To use a variable in this script, first ensure that the variable has been added to 
         * either the list contained in the ReadOnlyVariables property or the list contained in 
         * the ReadWriteVariables property of this script task, according to whether or not your
         * code needs to write to the variable.  To add the variable, save this script, close this instance of
         * Visual Studio, and update the ReadOnlyVariables and 
         * ReadWriteVariables properties in the Script Transformation Editor window.
         * To use a parameter in this script, follow the same steps. Parameters are always read-only.
         * 
         * Example of reading from a variable:
         *  DateTime startTime = (DateTime) Dts.Variables["System::StartTime"].Value;
         * 
         * Example of writing to a variable:
         *  Dts.Variables["User::myStringVariable"].Value = "new value";
         * 
         * Example of reading from a package parameter:
         *  int batchId = (int) Dts.Variables["$Package::batchId"].Value;
         *  
         * Example of reading from a project parameter:
         *  int batchId = (int) Dts.Variables["$Project::batchId"].Value;
         * 
         * Example of reading from a sensitive project parameter:
         *  int batchId = (int) Dts.Variables["$Project::batchId"].GetSensitiveValue();
         * */

        #endregion

        #region Help:  Firing Integration Services events from a script
        /* This script task can fire events for logging purposes.
         * 
         * Example of firing an error event:
         *  Dts.Events.FireError(18, "Process Values", "Bad value", "", 0);
         * 
         * Example of firing an information event:
         *  Dts.Events.FireInformation(3, "Process Values", "Processing has started", "", 0, ref fireAgain)
         * 
         * Example of firing a warning event:
         *  Dts.Events.FireWarning(14, "Process Values", "No values received for input", "", 0);
         * */
        #endregion

        #region Help:  Using Integration Services connection managers in a script
        /* Some types of connection managers can be used in this script task.  See the topic 
         * "Working with Connection Managers Programatically" for details.
         * 
         * Example of using an ADO.Net connection manager:
         *  object rawConnection = Dts.Connections["Sales DB"].AcquireConnection(Dts.Transaction);
         *  SqlConnection myADONETConnection = (SqlConnection)rawConnection;
         *  //Use the connection in some code here, then release the connection
         *  Dts.Connections["Sales DB"].ReleaseConnection(rawConnection);
         *
         * Example of using a File connection manager
         *  object rawConnection = Dts.Connections["Prices.zip"].AcquireConnection(Dts.Transaction);
         *  string filePath = (string)rawConnection;
         *  //Use the connection in some code here, then release the connection
         *  Dts.Connections["Prices.zip"].ReleaseConnection(rawConnection);
         * */
        #endregion


        /// <summary>
        /// This method is called when this script task executes in the control flow.
        /// Before returning from this method, set the value of Dts.TaskResult to indicate success or failure.
        /// To open Help, press F1.
        /// </summary> 
        public void Main()
        {
            //User::ArchiveFolder,User::QueueFolder,User::SourceFolder
            string sourceFolder = Dts.Variables["User::SourceFolder"].Value.ToString();
            string queueFolder = Dts.Variables["User::QueueFolder"].Value.ToString();
            string archiveFolder = Dts.Variables["User::ArchiveFolder"].Value.ToString();

            // confirm destination queue and archive folders exist
            string[] aQueueFolder = queueFolder.Split(@"\".ToCharArray());
            StringBuilder sb = new StringBuilder();
            foreach (string a in aQueueFolder)
            {
                if (a == String.Empty)
                    continue;

                sb.Append(a);
                sb.Append(@"\");
                if (!Directory.Exists(sb.ToString()))
                {
                    Directory.CreateDirectory(sb.ToString());
                }
            }

            string[] aArchiveFolder = archiveFolder.Split(@"\".ToCharArray());
            sb = new StringBuilder();
            foreach (string a in aArchiveFolder)
            {
                if (a == String.Empty)
                    continue;
 
                sb.Append(a);
                sb.Append(@"\");
                if (!Directory.Exists(sb.ToString()))
                {
                    Directory.CreateDirectory(sb.ToString());
                }
            }

            // move all queue files into archive 
            string[] files = Directory.GetFiles(queueFolder);
            if (files.Length > 1)
            {
                // create archive folder with date time in the name
                String archive_name = DateTime.Now.ToString("yyyyMMdd_hhmmss");
                Directory.CreateDirectory(archiveFolder + @"\" + archive_name);
                archiveFolder = archiveFolder + @"\" + archive_name + @"\";
            }

            foreach (string file in files)
            {
                string[] aFile = file.Split(@"\".ToCharArray());
                File.Move(file, archiveFolder + aFile[aFile.Length - 1]);
            }

            Dts.TaskResult = (int)ScriptResults.Success;
		}

        #region ScriptResults declaration
        /// <summary>
        /// This enum provides a convenient shorthand within the scope of this class for setting the
        /// result of the script.
        /// 
        /// This code was generated automatically.
        /// </summary>
        enum ScriptResults
        {
            Success = Microsoft.SqlServer.Dts.Runtime.DTSExecResult.Success,
            Failure = Microsoft.SqlServer.Dts.Runtime.DTSExecResult.Failure
        };
        #endregion

	}
}
~~~

Other Tasks: