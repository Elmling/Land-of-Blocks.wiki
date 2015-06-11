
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
			<h1>AntiBot.cs</h1>
			<p style="margin-top:10px;"><font size="4">This script will provide Land of Blocks a security system against botters. Simply, we throw users into a challenge and have them complete it. In return the client's that finished it will be given EXP in the stats they received the Random Event.</font></p>
			<p><font size="2">Function Guide Formatter -> AntiBot.cs Build Date 06/11/2015</font></p>
			</p>
		</div>
		<h3 style="border: 1px solid black;margin-left:5px;background-color:#58D3F7;padding-left:">Function #1 in AntiBot.cs</h3>
		<table style="border: 1px solid black;padding:10px;10px;10px;10px;background-color:#FAFAFA;margin-left:20px;width:40%;">
			<tr id="#th">
				<td style="width:20%;background-color:#FAFAFA;">
					<h2 style="background-color:red;border-radius: 8px;background-color: rgba(255, 6, 6, 0.7);">FUNCTION</h2>
				</td>
				<td style="text-align:left;background-color:#FAFAFA;">
					<h3 style="font-style: oblique;">fxDtsBrick::onPlayerTouch(%a,%b,%c)</h3>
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
					<h5 style="font-style: oblique;">We hook into this function to check if a bricks name value is set to a certain trigger word. If so, we perform a task for example: if a bricks name is set to "_respawn" then we simulate respawning the player.</h5>
				</td>
			</tr>
		</table>
		<h3 style="border: 1px solid black;margin-left:5px;background-color:#58D3F7;padding-left:">Function #2 in AntiBot.cs</h3>
		<table style="border: 1px solid black;padding:10px;10px;10px;10px;background-color:#FAFAFA;margin-left:20px;width:40%;">
			<tr id="#th">
				<td style="width:20%;background-color:#FAFAFA;">
					<h2 style="background-color:red;border-radius: 8px;background-color: rgba(255, 6, 6, 0.7);">FUNCTION</h2>
				</td>
				<td style="text-align:left;background-color:#FAFAFA;">
					<h3 style="font-style: oblique;">gameConnection::beginRandomEvent(%client,%skill)</h3>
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
					<h5 style="font-style: oblique;">This function starts a player and sets them into the Random Event mode. We intialize variables, perform logic checks, and other similiar tasks.</h5>
				</td>
			</tr>
		</table>
	</div>
	</body>
</html>