
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/100tfa/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/100tfa/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<!--[if !mso]>
<style>
v\:* {behavior:url(#default#VML);}
o\:* {behavior:url(#default#VML);}
x\:* {behavior:url(#default#VML);}
.shape {behavior:url(#default#VML);}
</style>
<![endif]-->
<style>
<!--table
	{mso-displayed-decimal-separator:"\,";
	mso-displayed-thousand-separator:" ";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding:0px;
	mso-ignore:padding;
	color:black;
	font-size:9.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72">



<table>

<TR><th>Service</th><th>Description</th><th>3rd   party API used</th><th>Implementation   status</th><th>Dev env</th><th>Test   env</th><th>Prod env</th><th>Comment</th><th>Programming   language</th><th>Git Repo URL</th></tr>

<TR><td>Bring postal   code</td><td>Exposes address and zip-code info via REST   API</td><td>bring.no</td><td>functional   draft</td><td></td><td></td><td></td><td></td><td>Java</td><td><a   target="_blank" href="   https://github.com/Central-Integration-Platform/CIP-Postcode-Integration   ">https://github.com/Central-Integration-Platform/CIP-Postcode-Integration</a></td></tr>

<TR><td>Brønnøysund   registeret</td><td>Exposes company info via REST   API</td><td>brreg.no</td><td>functional   draft</td><td></td><td></td><td></td><td>Was   ready for production</td><td>Java</td><td><a   target="_blank" href="   https://github.com/Central-Integration-Platform/CIP-Bronnoysund-Integration   ">https://github.com/Central-Integration-Platform/CIP-Bronnoysund-Integration</a></td></tr>

<TR><td>Elhub AG -   message-in</td><td>Receives data from   Elhub</td><td>elhub.no</td><td>production-ready</td><td></td><td>DNB   runs POC</td><td>GK runs POC</td><td>GK running POC,   Finnish between CIP <-> Elhub. Missing import of new   Meterpoints(dashboard?) </td><td>Java</td><td><a   target="_blank" href="   https://github.com/Central-Integration-Platform/CIP-ELHUB-Message-In   ">https://github.com/Central-Integration-Platform/CIP-ELHUB-Message-In</a></td></tr>

<TR><td>Elhub AG -   message-sender</td><td>Sends data to   Elhub</td><td>elhub.no</td><td>production-ready</td><td></td><td>DNB   runs POC</td><td>GK runs POC</td><td></td><td>Java</td><td><a   target="_blank" href="   https://github.com/Central-Integration-Platform/CIP-ELHUB-Message-Sender   ">https://github.com/Central-Integration-Platform/CIP-ELHUB-Message-Sender</a></td></tr>

<TR><td>Elhub AG - access   request   builder</td><td></td><td></td><td>production-ready</td><td></td><td>DNB   runs POC</td><td>GK runs POC</td><td></td><td>Java</td><td><a   target="_blank" href="   https://github.com/Central-Integration-Platform/CIP-ELHUB-AccessRequest-Builder   ">https://github.com/Central-Integration-Platform/CIP-ELHUB-AccessRequest-Builder</a></td></tr>

<TR><td>Elhub AG -   converter</td><td>Converts Elhub's data to CIP   format</td><td></td><td>production-ready</td><td>date   fix</td><td>DNB runs POC</td><td>GK runs POC</td><td></td><td>Java</td><td><a   target="_blank" href="   https://github.com/Central-Integration-Platform/CIP-ELHUB-Converter   ">https://github.com/Central-Integration-Platform/CIP-ELHUB-Converter</a></td></tr>

<TR><td>Elhub AG - meter   values </td><td>Exposes CIP meter values via a REST   API</td><td></td><td>production-ready</td><td>auth   added +     date fix</td><td>DNB runs POC</td><td>GK runs   POC</td><td>GK running   POC</td><td>Java</td><td></td></tr>

<TR><td>Elhub for rollen   netteier</td><td>Sends and receives market process in role as   grid-owner</td><td></td><td>incomplete</td><td></td><td></td><td></td><td>Not   finished by CEH (CIP <-> Elhub is   working)</td><td>Java</td><td></td></tr>

<TR><td>Elhub for rollen   Strømleverandør</td><td>Sends and receives market process in role as supplier.</td><td></td><td>incomplete</td><td></td><td></td><td></td><td>Not finished by CEH (CIP <-> Elhub is   working)</td><td>Java</td><td></td></tr>

<TR><td>Send metervalues to Elhub</td><td>Sends metervalues to   Elhub</td><td></td><td>incomplete</td><td></td><td></td><td></td><td>Not   finished by CEH</td><td>Java</td><td></td></tr>
<TR><td>The Norweigian tad   Adm. /National Population Register</td><td>This is used to verify   the social security number against National population register is real, get   notify when data is changed or persons status is changed(dead,   emigrate)</td><td></td><td>incomplete</td><td></td><td></td><td></td><td>Not   finished by CEH</td><td>Java</td><td><a   target="_blank" href="   https://github.com/Central-Integration-Platform/CIP-Folkeregisteret-Integration   ">https://github.com/Central-Integration-Platform/CIP-Folkeregisteret-Integration</a></td></tr>
<TR><td>Central invoicing   (Gjennomfakturering) for powersupplier</td><td>Supplier  receive invoicing basis for   grid-rental,  when the supplier   invoicing enduser  on behalf of   grid-owner.   </td><td></td><td>incomplete</td><td></td><td></td><td></td><td>Not   finished by CEH</td><td>Java</td><td></td></tr>

<TR><td>Central invoicing   (Gjennomfakturering) for grid owner</td><td>Grid-owner sends   invoicing basis  when the supplier   invoicing enduser for grid-rental on behalf of grid-owner.</td><td></td><td>incomplete</td><td></td><td></td><td></td><td>Not   finished by CEH</td><td>Java</td><td><a   target="_blank" href=" https://github.com/Central-Integration-Platform/CIP-SendGrid-Integration   ">https://github.com/Central-Integration-Platform/CIP-SendGrid-Integration</a></td></tr>

<TR><td>Kredinor</td><td>Credit   company: Handling unpaid bills sent to enduser. Handling status change on the   bill (New , status change, bill is paid.   etc)</td><td>?</td><td>incomplete</td><td></td><td></td><td></td><td></td><td>Java</td><td><a   target="_blank" href="   https://github.com/Central-Integration-Platform/CIP-Kredinor-API     https://github.com/Central-Integration-Platform/CIP-Kredinor-File-Transfer     https://github.com/Central-Integration-Platform/CIP-Kredinor-File-Response   ">https://github.com/Central-Integration-Platform/CIP-Kredinor-API     https://github.com/Central-Integration-Platform/CIP-Kredinor-File-Transfer       https://github.com/Central-Integration-Platform/CIP-Kredinor-File-Response</a></td></tr>

<TR><td>Credit   rating</td><td>Credit rate enduser customer want to check   </td><td>bisnode.com</td><td>incomplete</td><td></td><td></td><td></td><td></td><td>Java</td><td><a   target="_blank" href="   https://github.com/Central-Integration-Platform/CIP-Credit-Rating-Integration   ">https://github.com/Central-Integration-Platform/CIP-Credit-Rating-Integration</a></td></tr>

<TR><td>NATT (Quant   flow)</td><td>Nettalliansen(alliance for many grid-owner) use   this for collect metervalues in their   grid-stystem.</td><td>?</td><td>incomplete</td><td></td><td></td><td></td><td>Not   finished by CEH</td><td>Java</td><td><a   target="_blank" href="   https://github.com/Central-Integration-Platform/CIP-Quant-flow-Integration   ">https://github.com/Central-Integration-Platform/CIP-Quant-flow-Integration</a></td></tr>

<TR><td>NATT - Work Order   (Powercatch)</td><td>Tool for Nettalliansen(alliance for many   grid-owner) for handling meter and other technical   components.</td><td>?</td><td>incomplete</td><td></td><td></td><td></td><td>Not   finished by CEH</td><td>Java</td><td><a   target="_blank" href="   https://github.com/Central-Integration-Platform/CIP-Workorder-Integration   ">https://github.com/Central-Integration-Platform/CIP-Workorder-Integration</a></td></tr>

<TR><td>Send   SMS</td><td>Send SMS,Received status for sending in a table, next   step is to forward the response to customer (when customer wants to pay for   develop  API for CIP-> customer ) </td><td>linkmobility.com</td><td>production</td><td></td><td></td><td>AOF,MalterVinje,       Saudefaldene</td><td></td><td>Go</td><td><a   target="_blank" href="   https://github.com/Central-Integration-Platform/cip-sms-out   ">https://github.com/Central-Integration-Platform/cip-sms-out</a></td></tr>

<TR><td>Receive   SMS</td><td>Receives SMS from a person, and forward the SMS to   Customer.</td><td></td><td>functional   draft</td><td></td><td></td><td></td><td></td><td>Java</td><td><a   target="_blank" href="   https://github.com/Central-Integration-Platform/CIP-Receive-SMS-Integration   ">https://github.com/Central-Integration-Platform/CIP-Receive-SMS-Integration</a></td></tr>
<TR><td>Send   email</td><td>Generates and sends e-mail with/without   attachments</td><td></td><td>functional   draft</td><td></td><td></td><td></td><td></td><td>Java</td><td></td></tr>

<TR><td>Receive   email</td><td>Receives email and can forward it to   customer.</td><td></td><td>incomplete</td><td></td><td></td><td></td><td></td><td></td><td><a   target="_blank" href="   https://github.com/Central-Integration-Platform/CIP-Receive-Email-Integration   ">https://github.com/Central-Integration-Platform/CIP-Receive-Email-Integration</a></td></tr>

<TR><td>Lindorf</td><td>Credit   company : Handling unpaid bill's  sendt   to enduser. Handling status change on the bill (New , status change, bill is   paid. etc)</td><td></td><td>incomplete</td><td></td><td></td><td></td><td>Not   finished by   CEH</td><td></td><td></td></tr>
<TR><td>SVEA   finans</td><td>Credit company : Handling unpaid bill's  sendt to enduser. Handling status change on   the bill (New , status change, bill is paid. etc)</td><td></td><td>incomplete</td><td></td><td></td><td></td><td>Not   finished by CEH</td><td></td><td><a   target="_blank" href="   https://github.com/Central-Integration-Platform/CIP-Svea-API       https://github.com/Central-Integration-Platform/CIP-Svea-Finans-File-Transfer   ">https://github.com/Central-Integration-Platform/CIP-Svea-API     https://github.com/Central-Integration-Platform/CIP-Svea-Finans-File-Transfer</a></td></tr>

<TR><td>Elsmart</td><td>System   for handling new or change in fusebox, powercord or other thing that required   exsternal   persons.</td><td></td><td>incomplete</td><td></td><td></td><td></td><td>Not   finished by CEH</td><td>Java</td><td><a   target="_blank" href="   https://github.com/Central-Integration-Platform/CIP-Elsmart-Integration   ">https://github.com/Central-Integration-Platform/CIP-Elsmart-Integration</a></td></tr>
<TR><td>Visma   Business</td><td>Sending economic report to Visma instead of   files</td><td></td><td>incomplete</td><td></td><td></td><td></td><td>Not   finished by   CEH</td><td></td><td></td></tr>

<TR><td>BankId   login</td><td>Authentication via Norwegian   BankID</td><td>signicat.com</td><td>functional draft</td><td></td><td></td><td></td><td>AOF   wanted this, but did not want to use   it.</td><td>Java</td><td><a   target="_blank" href="   https://github.com/Central-Integration-Platform/CIP-Signicat-Integration     https://github.com/Central-Integration-Platform/cip-signicat-student   ">https://github.com/Central-Integration-Platform/CIP-Signicat-Integration       https://github.com/Central-Integration-Platform/cip-signicat-student</a></td></tr>

<TR><td>Document   signing</td><td>Digital documen signing   (PDF)</td><td>signicat.com</td><td>functional   draft</td><td></td><td></td><td></td><td>It   has a frontend also. AOF wanted this, but did not want to use   it.</td><td>Java</td><td><a   target="_blank" href="   https://github.com/Central-Integration-Platform/CIP-DocSign-Integration   ">https://github.com/Central-Integration-Platform/CIP-DocSign-Integration</a></td></tr>

<TR><td>Cadastral   (Matrikkel)</td><td>Official register in Norway for information   about building/apartment data such as xy coordinates, owner. Address,   etc</td><td></td><td>functional   draft</td><td></td><td></td><td></td><td></td><td>Java</td><td><a   target="_blank" href="   https://github.com/Central-Integration-Platform/CIP-Cadastral-Integration   ">https://github.com/Central-Integration-Platform/CIP-Cadastral-Integration</a></td></tr>

<TR><td>Nordpool</td><td>Exposes   day ahead & historical electricity prices via REST   API</td><td>nordpoolgroup.com</td><td>production-ready</td><td></td><td>SF   is testing</td><td></td><td>Saudefaldene(SF)  ready   Q1/2023</td><td>Java</td><td><a   target="_blank" href="   https://github.com/Central-Integration-Platform/CIP-Nordpool-Integration   ">https://github.com/Central-Integration-Platform/CIP-Nordpool-Integration</a></td></tr>

<TR><td>Weather   predictions</td><td>Exposes weather predictions  via REST API (temprature and   precipitation)</td><td>nena.no</td><td>production-ready</td><td></td><td>SF   is testing</td><td></td><td>Saudefaldene(SF)  ready Q1/2023     More data provider will be added:   MET/YR</td><td>Java</td><td><a target="_blank"   href="   https://github.com/Central-Integration-Platform/CIP-Weather-Integration   ">https://github.com/Central-Integration-Platform/CIP-Weather-Integration</a></td></tr>

</table>



</body>
[SatusIntegrasjonerV2.xlsx](https://github.com/Central-Integration-Platform/Wiki_template/files/9919142/SatusIntegrasjonerV2.xlsx)


</html>
