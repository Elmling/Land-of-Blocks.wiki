
<html>
	<head>
		<style>
			th, td{
				border: 1px solid black;
				border-radius: 8px;
			}
			td{
				text-align: center;
				padding:1px;
			}
			h3,h5{
				margin-left: 10px;
			}
			table{
				width:100%;
			}
		</style>
		<script>
		</script>
	</head>
	<body style="background-color:#E6E6E6;">
	<div>
		<div style="border: 1px solid black;background-color:#FAFAFA;padding:20px; 20px; 20px; 20px;margin-left:17px;">
			<h1>Avatar.cs</h1>
			<p style="margin-top:10px;"><font size="4">This script provides our overall functionality on how applying avatars, disabling avatar changes and other avatar-taks will be handled. </font></p>
			<p><font size="2">Function Guide Formatter -> Avatar.cs Build Date 06/12/2015</font></p>
			</p>
		</div>
		<h3 style="border: 1px solid black;margin-left:5px;background-color:#58D3F7;padding-left:">Function #1 in Avatar.cs</h3>
		<table style="border: 1px solid black;padding:10px;10px;10px;10px;background-color:#FAFAFA;margin-left:20px;width:40%;">
			<tr id="#th">
				<td style="width:20%;background-color:#FAFAFA;">
					<h2 style="background-color:red;border-radius: 8px;background-color: rgba(255, 6, 6, 0.7);">FUNCTION</h2>
				</td>
				<td style="text-align:left;background-color:#FAFAFA;">
					<h3 style="font-style: oblique;">gameconnection::applyBodyParts(%client,%a,%b,%c,%d,%e,%f,%g,%h,%i,%j,%k,%l)</h3>
				</td>
			</tr>
			<tr id="#th">
				<td style="width:20%;background-color:#FAFAFA;">
					<h2 style="background-color:green;border-radius: 8px;background-color: rgba(14, 252, 6, 0.7);">RETURNS</h2>
				</td>
				<td style="text-align:left;background-color:#FAFAFA;">
					<h3 style="font-style: oblique;">Parent Value</h3>
				</td>
			</tr>
			<tr id="#th">
				<td style="width:20%;background-color:#FAFAFA;">
					<h2 style="background-color:yellow;border-radius: 8px;background-color: rgba(252, 248, 6, 0.7);">DESCRIPTION</h2>
				</td>
				<td style="text-align:left;background-color:#FAFAFA;">
					<h5 style="font-style: oblique;">We hook into this function to allow the server to give avatar changes only when expected by the server itself.</h5>
				</td>
			</tr>
		</table>
		<h3 style="border: 1px solid black;margin-left:5px;background-color:#58D3F7;padding-left:">Function #2 in Avatar.cs</h3>
		<table style="border: 1px solid black;padding:10px;10px;10px;10px;background-color:#FAFAFA;margin-left:20px;width:40%;">
			<tr id="#th">
				<td style="width:20%;background-color:#FAFAFA;">
					<h2 style="background-color:red;border-radius: 8px;background-color: rgba(255, 6, 6, 0.7);">FUNCTION</h2>
				</td>
				<td style="text-align:left;background-color:#FAFAFA;">
					<h3 style="font-style: oblique;">GameConnection::applyBodyColors(%client,%a,%b,%c,%d,%e,%f,%g,%h,%i,%j,%k,%l)</h3>
				</td>
			</tr>
			<tr id="#th">
				<td style="width:20%;background-color:#FAFAFA;">
					<h2 style="background-color:green;border-radius: 8px;background-color: rgba(14, 252, 6, 0.7);">RETURNS</h2>
				</td>
				<td style="text-align:left;background-color:#FAFAFA;">
					<h3 style="font-style: oblique;">Parent Value</h3>
				</td>
			</tr>
			<tr id="#th">
				<td style="width:20%;background-color:#FAFAFA;">
					<h2 style="background-color:yellow;border-radius: 8px;background-color: rgba(252, 248, 6, 0.7);">DESCRIPTION</h2>
				</td>
				<td style="text-align:left;background-color:#FAFAFA;">
					<h5 style="font-style: oblique;">We hook into this function to only let users change avatars when the server itself expects it.</h5>
				</td>
			</tr>
		</table>
		<h3 style="border: 1px solid black;margin-left:5px;background-color:#58D3F7;padding-left:">Function #3 in Avatar.cs</h3>
		<table style="border: 1px solid black;padding:10px;10px;10px;10px;background-color:#FAFAFA;margin-left:20px;width:40%;">
			<tr id="#th">
				<td style="width:20%;background-color:#FAFAFA;">
					<h2 style="background-color:red;border-radius: 8px;background-color: rgba(255, 6, 6, 0.7);">FUNCTION</h2>
				</td>
				<td style="text-align:left;background-color:#FAFAFA;">
					<h3 style="font-style: oblique;">equipPlayer(%player,%this)</h3>
				</td>
			</tr>
			<tr id="#th">
				<td style="width:20%;background-color:#FAFAFA;">
					<h2 style="background-color:green;border-radius: 8px;background-color: rgba(14, 252, 6, 0.7);">RETURNS</h2>
				</td>
				<td style="text-align:left;background-color:#FAFAFA;">
					<h3 style="font-style: oblique;">Void</h3>
				</td>
			</tr>
			<tr id="#th">
				<td style="width:20%;background-color:#FAFAFA;">
					<h2 style="background-color:yellow;border-radius: 8px;background-color: rgba(252, 248, 6, 0.7);">DESCRIPTION</h2>
				</td>
				<td style="text-align:left;background-color:#FAFAFA;">
					<h5 style="font-style: oblique;">Should be called on an Ai Player. If true the Ai Player will call a few functions to equip them with the item image.</h5>
				</td>
			</tr>
		</table>
		<h3 style="border: 1px solid black;margin-left:5px;background-color:#58D3F7;padding-left:">Function #4 in Avatar.cs</h3>
		<table style="border: 1px solid black;padding:10px;10px;10px;10px;background-color:#FAFAFA;margin-left:20px;width:40%;">
			<tr id="#th">
				<td style="width:20%;background-color:#FAFAFA;">
					<h2 style="background-color:red;border-radius: 8px;background-color: rgba(255, 6, 6, 0.7);">FUNCTION</h2>
				</td>
				<td style="text-align:left;background-color:#FAFAFA;">
					<h3 style="font-style: oblique;">function dressPlayer(%player,%this)</h3>
				</td>
			</tr>
			<tr id="#th">
				<td style="width:20%;background-color:#FAFAFA;">
					<h2 style="background-color:green;border-radius: 8px;background-color: rgba(14, 252, 6, 0.7);">RETURNS</h2>
				</td>
				<td style="text-align:left;background-color:#FAFAFA;">
					<h3 style="font-style: oblique;">Void</h3>
				</td>
			</tr>
			<tr id="#th">
				<td style="width:20%;background-color:#FAFAFA;">
					<h2 style="background-color:yellow;border-radius: 8px;background-color: rgba(252, 248, 6, 0.7);">DESCRIPTION</h2>
				</td>
				<td style="text-align:left;background-color:#FAFAFA;">
					<h5 style="font-style: oblique;">This is a support function to handle address changing avatars in Land of Blocks.</h5>
				</td>
			</tr>
		</table>
		<h3 style="border: 1px solid black;margin-left:5px;background-color:#58D3F7;padding-left:">Function #5 in Avatar.cs</h3>
		<table style="border: 1px solid black;padding:10px;10px;10px;10px;background-color:#FAFAFA;margin-left:20px;width:40%;">
			<tr id="#th">
				<td style="width:20%;background-color:#FAFAFA;">
					<h2 style="background-color:red;border-radius: 8px;background-color: rgba(255, 6, 6, 0.7);">FUNCTION</h2>
				</td>
				<td style="text-align:left;background-color:#FAFAFA;">
					<h3 style="font-style: oblique;">lob_getRandomAvatarColor()</h3>
				</td>
			</tr>
			<tr id="#th">
				<td style="width:20%;background-color:#FAFAFA;">
					<h2 style="background-color:green;border-radius: 8px;background-color: rgba(14, 252, 6, 0.7);">RETURNS</h2>
				</td>
				<td style="text-align:left;background-color:#FAFAFA;">
					<h3 style="font-style: oblique;">String - (Contains an RGB value)</h3>
				</td>
			</tr>
			<tr id="#th">
				<td style="width:20%;background-color:#FAFAFA;">
					<h2 style="background-color:yellow;border-radius: 8px;background-color: rgba(252, 248, 6, 0.7);">DESCRIPTION</h2>
				</td>
				<td style="text-align:left;background-color:#FAFAFA;">
					<h5 style="font-style: oblique;">Get a random color, returns a string containing an RGB value.</h5>
				</td>
			</tr>
		</table>
		<h3 style="border: 1px solid black;margin-left:5px;background-color:#58D3F7;padding-left:">Function #6 in Avatar.cs</h3>
		<table style="border: 1px solid black;padding:10px;10px;10px;10px;background-color:#FAFAFA;margin-left:20px;width:40%;">
			<tr id="#th">
				<td style="width:20%;background-color:#FAFAFA;">
					<h2 style="background-color:red;border-radius: 8px;background-color: rgba(255, 6, 6, 0.7);">FUNCTION</h2>
				</td>
				<td style="text-align:left;background-color:#FAFAFA;">
					<h3 style="font-style: oblique;">serverCmdPopulateAvatar(%client)</h3>
				</td>
			</tr>
			<tr id="#th">
				<td style="width:20%;background-color:#FAFAFA;">
					<h2 style="background-color:green;border-radius: 8px;background-color: rgba(14, 252, 6, 0.7);">RETURNS</h2>
				</td>
				<td style="text-align:left;background-color:#FAFAFA;">
					<h3 style="font-style: oblique;">Void</h3>
				</td>
			</tr>
			<tr id="#th">
				<td style="width:20%;background-color:#FAFAFA;">
					<h2 style="background-color:yellow;border-radius: 8px;background-color: rgba(252, 248, 6, 0.7);">DESCRIPTION</h2>
				</td>
				<td style="text-align:left;background-color:#FAFAFA;">
					<h5 style="font-style: oblique;">Populates avatars to the client. This only populates avatars the client is on their Donation object.</h5>
				</td>
			</tr>
		</table>
		<h3 style="border: 1px solid black;margin-left:5px;background-color:#58D3F7;padding-left:">Function #7 in Avatar.cs</h3>
		<table style="border: 1px solid black;padding:10px;10px;10px;10px;background-color:#FAFAFA;margin-left:20px;width:40%;">
			<tr id="#th">
				<td style="width:20%;background-color:#FAFAFA;">
					<h2 style="background-color:red;border-radius: 8px;background-color: rgba(255, 6, 6, 0.7);">FUNCTION</h2>
				</td>
				<td style="text-align:left;background-color:#FAFAFA;">
					<h3 style="font-style: oblique;">serverCmdgetAvatarInfo(%client,%text)</h3>
				</td>
			</tr>
			<tr id="#th">
				<td style="width:20%;background-color:#FAFAFA;">
					<h2 style="background-color:green;border-radius: 8px;background-color: rgba(14, 252, 6, 0.7);">RETURNS</h2>
				</td>
				<td style="text-align:left;background-color:#FAFAFA;">
					<h3 style="font-style: oblique;">Void</h3>
				</td>
			</tr>
			<tr id="#th">
				<td style="width:20%;background-color:#FAFAFA;">
					<h2 style="background-color:yellow;border-radius: 8px;background-color: rgba(252, 248, 6, 0.7);">DESCRIPTION</h2>
				</td>
				<td style="text-align:left;background-color:#FAFAFA;">
					<h5 style="font-style: oblique;">Sends an avatar's information provided by the server, to the client specified.</h5>
				</td>
			</tr>
		</table>
		<h3 style="border: 1px solid black;margin-left:5px;background-color:#58D3F7;padding-left:">Function #8 in Avatar.cs</h3>
		<table style="border: 1px solid black;padding:10px;10px;10px;10px;background-color:#FAFAFA;margin-left:20px;width:40%;">
			<tr id="#th">
				<td style="width:20%;background-color:#FAFAFA;">
					<h2 style="background-color:red;border-radius: 8px;background-color: rgba(255, 6, 6, 0.7);">FUNCTION</h2>
				</td>
				<td style="text-align:left;background-color:#FAFAFA;">
					<h3 style="font-style: oblique;">serverCmdAvatar(%this,%id)</h3>
				</td>
			</tr>
			<tr id="#th">
				<td style="width:20%;background-color:#FAFAFA;">
					<h2 style="background-color:green;border-radius: 8px;background-color: rgba(14, 252, 6, 0.7);">RETURNS</h2>
				</td>
				<td style="text-align:left;background-color:#FAFAFA;">
					<h3 style="font-style: oblique;">Void</h3>
				</td>
			</tr>
			<tr id="#th">
				<td style="width:20%;background-color:#FAFAFA;">
					<h2 style="background-color:yellow;border-radius: 8px;background-color: rgba(252, 248, 6, 0.7);">DESCRIPTION</h2>
				</td>
				<td style="text-align:left;background-color:#FAFAFA;">
					<h5 style="font-style: oblique;">This function allows Clients to access this command to tell the server to change their player object's avatar.</h5>
				</td>
			</tr>
		</table>
		<h3 style="border: 1px solid black;margin-left:5px;background-color:#58D3F7;padding-left:">Function #9 in Avatar.cs</h3>
		<table style="border: 1px solid black;padding:10px;10px;10px;10px;background-color:#FAFAFA;margin-left:20px;width:40%;">
			<tr id="#th">
				<td style="width:20%;background-color:#FAFAFA;">
					<h2 style="background-color:red;border-radius: 8px;background-color: rgba(255, 6, 6, 0.7);">FUNCTION</h2>
				</td>
				<td style="text-align:left;background-color:#FAFAFA;">
					<h3 style="font-style: oblique;">lob_giveAvatar(%player,%name)</h3>
				</td>
			</tr>
			<tr id="#th">
				<td style="width:20%;background-color:#FAFAFA;">
					<h2 style="background-color:green;border-radius: 8px;background-color: rgba(14, 252, 6, 0.7);">RETURNS</h2>
				</td>
				<td style="text-align:left;background-color:#FAFAFA;">
					<h3 style="font-style: oblique;">Void</h3>
				</td>
			</tr>
			<tr id="#th">
				<td style="width:20%;background-color:#FAFAFA;">
					<h2 style="background-color:yellow;border-radius: 8px;background-color: rgba(252, 248, 6, 0.7);">DESCRIPTION</h2>
				</td>
				<td style="text-align:left;background-color:#FAFAFA;">
					<h5 style="font-style: oblique;">Tells the server to give a client's player an avatar, specified by the name. Avatar data resides in .slo.donation object.</h5>
				</td>
			</tr>
		</table>
		<h3 style="border: 1px solid black;margin-left:5px;background-color:#58D3F7;padding-left:">Function #10 in Avatar.cs</h3>
		<table style="border: 1px solid black;padding:10px;10px;10px;10px;background-color:#FAFAFA;margin-left:20px;width:40%;">
			<tr id="#th">
				<td style="width:20%;background-color:#FAFAFA;">
					<h2 style="background-color:red;border-radius: 8px;background-color: rgba(255, 6, 6, 0.7);">FUNCTION</h2>
				</td>
				<td style="text-align:left;background-color:#FAFAFA;">
					<h3 style="font-style: oblique;">serverCmdGiveAvatar(%this,%player,%name)</h3>
				</td>
			</tr>
			<tr id="#th">
				<td style="width:20%;background-color:#FAFAFA;">
					<h2 style="background-color:green;border-radius: 8px;background-color: rgba(14, 252, 6, 0.7);">RETURNS</h2>
				</td>
				<td style="text-align:left;background-color:#FAFAFA;">
					<h3 style="font-style: oblique;">Void</h3>
				</td>
			</tr>
			<tr id="#th">
				<td style="width:20%;background-color:#FAFAFA;">
					<h2 style="background-color:yellow;border-radius: 8px;background-color: rgba(252, 248, 6, 0.7);">DESCRIPTION</h2>
				</td>
				<td style="text-align:left;background-color:#FAFAFA;">
					<h5 style="font-style: oblique;">This function provides Admins a Server Command that gives a client an avatar, specified by %name.</h5>
				</td>
			</tr>
		</table>
	</div>
	</body>
</html>