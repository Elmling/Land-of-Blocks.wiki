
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
			<h1>Combat.cs</h1>
			<p style="margin-top:10px;"><font size="4">This script handles everything to do with how Land of Blocks handles the combat system.</font></p>
			<p><font size="2">Function Guide Formatter -> Combat.cs Build Date 06/21/2015</font></p>
			</p>
		</div>
		<h3 style="border: 1px solid black;margin-left:5px;background-color:#58D3F7;padding-left:">Function #1 in Combat.cs</h3>
		<table style="border: 1px solid black;padding:10px;10px;10px;10px;background-color:#FAFAFA;margin-left:20px;width:40%;">
			<tr id="#th">
				<td style="width:20%;background-color:#FAFAFA;">
					<h2 style="background-color:red;border-radius: 8px;background-color: rgba(255, 6, 6, 0.7);">FUNCTION</h2>
				</td>
				<td style="text-align:left;background-color:#FAFAFA;">
					<h3 style="font-style: oblique;">GameConnection::onDeath(%this,%obj,%killer,%type,%area)</h3>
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
					<h5 style="font-style: oblique;">We hook into this function to do some checks like, declining a trade, adding PVP points if applicable, etc.</h5>
				</td>
			</tr>
		</table>
		<h3 style="border: 1px solid black;margin-left:5px;background-color:#58D3F7;padding-left:">Function #2 in Combat.cs</h3>
		<table style="border: 1px solid black;padding:10px;10px;10px;10px;background-color:#FAFAFA;margin-left:20px;width:40%;">
			<tr id="#th">
				<td style="width:20%;background-color:#FAFAFA;">
					<h2 style="background-color:red;border-radius: 8px;background-color: rgba(255, 6, 6, 0.7);">FUNCTION</h2>
				</td>
				<td style="text-align:left;background-color:#FAFAFA;">
					<h3 style="font-style: oblique;">serverCmdSuicide(%a,%b,%c,%d)</h3>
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
					<h5 style="font-style: oblique;">We hook into this function to prevent users from suiciding if applicable.</h5>
				</td>
			</tr>
		</table>
		<h3 style="border: 1px solid black;margin-left:5px;background-color:#58D3F7;padding-left:">Function #3 in Combat.cs</h3>
		<table style="border: 1px solid black;padding:10px;10px;10px;10px;background-color:#FAFAFA;margin-left:20px;width:40%;">
			<tr id="#th">
				<td style="width:20%;background-color:#FAFAFA;">
					<h2 style="background-color:red;border-radius: 8px;background-color: rgba(255, 6, 6, 0.7);">FUNCTION</h2>
				</td>
				<td style="text-align:left;background-color:#FAFAFA;">
					<h3 style="font-style: oblique;">lob_doQuestDrop(%npc,%client)</h3>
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
					<h5 style="font-style: oblique;">Attempts to drop a "Quest Item" if the user is currently pending on one.</h5>
				</td>
			</tr>
		</table>
		<h3 style="border: 1px solid black;margin-left:5px;background-color:#58D3F7;padding-left:">Function #4 in Combat.cs</h3>
		<table style="border: 1px solid black;padding:10px;10px;10px;10px;background-color:#FAFAFA;margin-left:20px;width:40%;">
			<tr id="#th">
				<td style="width:20%;background-color:#FAFAFA;">
					<h2 style="background-color:red;border-radius: 8px;background-color: rgba(255, 6, 6, 0.7);">FUNCTION</h2>
				</td>
				<td style="text-align:left;background-color:#FAFAFA;">
					<h3 style="font-style: oblique;">gameConnection::lobKill(%this,%client2)</h3>
				</td>
			</tr>
			<tr id="#th">
				<td style="width:20%;background-color:#FAFAFA;">
					<h2 style="background-color:green;border-radius: 8px;background-color: rgba(14, 252, 6, 0.7);">RETURNS</h2>
				</td>
				<td style="text-align:left;background-color:#FAFAFA;">
					<h3 style="font-style: oblique;">Player::Damage Value</h3>
				</td>
			</tr>
			<tr id="#th">
				<td style="width:20%;background-color:#FAFAFA;">
					<h2 style="background-color:yellow;border-radius: 8px;background-color: rgba(252, 248, 6, 0.7);">DESCRIPTION</h2>
				</td>
				<td style="text-align:left;background-color:#FAFAFA;">
					<h5 style="font-style: oblique;">This function is how Land of Blocks handles death. We do some checks, write to the chat, etc.</h5>
				</td>
			</tr>
		</table>
		<h3 style="border: 1px solid black;margin-left:5px;background-color:#58D3F7;padding-left:">Function #5 in Combat.cs</h3>
		<table style="border: 1px solid black;padding:10px;10px;10px;10px;background-color:#FAFAFA;margin-left:20px;width:40%;">
			<tr id="#th">
				<td style="width:20%;background-color:#FAFAFA;">
					<h2 style="background-color:red;border-radius: 8px;background-color: rgba(255, 6, 6, 0.7);">FUNCTION</h2>
				</td>
				<td style="text-align:left;background-color:#FAFAFA;">
					<h3 style="font-style: oblique;">aiplayer::lobKill(%this,%client2)</h3>
				</td>
			</tr>
			<tr id="#th">
				<td style="width:20%;background-color:#FAFAFA;">
					<h2 style="background-color:green;border-radius: 8px;background-color: rgba(14, 252, 6, 0.7);">RETURNS</h2>
				</td>
				<td style="text-align:left;background-color:#FAFAFA;">
					<h3 style="font-style: oblique;">AIPlayer::Damage Value</h3>
				</td>
			</tr>
			<tr id="#th">
				<td style="width:20%;background-color:#FAFAFA;">
					<h2 style="background-color:yellow;border-radius: 8px;background-color: rgba(252, 248, 6, 0.7);">DESCRIPTION</h2>
				</td>
				<td style="text-align:left;background-color:#FAFAFA;">
					<h5 style="font-style: oblique;">Equivalent to the above function.</h5>
				</td>
			</tr>
		</table>
		<h3 style="border: 1px solid black;margin-left:5px;background-color:#58D3F7;padding-left:">Function #6 in Combat.cs</h3>
		<table style="border: 1px solid black;padding:10px;10px;10px;10px;background-color:#FAFAFA;margin-left:20px;width:40%;">
			<tr id="#th">
				<td style="width:20%;background-color:#FAFAFA;">
					<h2 style="background-color:red;border-radius: 8px;background-color: rgba(255, 6, 6, 0.7);">FUNCTION</h2>
				</td>
				<td style="text-align:left;background-color:#FAFAFA;">
					<h3 style="font-style: oblique;">gameConnection::dropFullInventory(%this)</h3>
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
					<h5 style="font-style: oblique;">This function usually gets called when a player is wanted and has been killed. Does what it says, drops a users full Inventory.</h5>
				</td>
			</tr>
		</table>
		<h3 style="border: 1px solid black;margin-left:5px;background-color:#58D3F7;padding-left:">Function #7 in Combat.cs</h3>
		<table style="border: 1px solid black;padding:10px;10px;10px;10px;background-color:#FAFAFA;margin-left:20px;width:40%;">
			<tr id="#th">
				<td style="width:20%;background-color:#FAFAFA;">
					<h2 style="background-color:red;border-radius: 8px;background-color: rgba(255, 6, 6, 0.7);">FUNCTION</h2>
				</td>
				<td style="text-align:left;background-color:#FAFAFA;">
					<h3 style="font-style: oblique;">gameConnection::dropRandomItemFromInventory(%this)</h3>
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
					<h5 style="font-style: oblique;">We utilize this function to drop a random item from a players Inventory, if they die in the Wilderness.</h5>
				</td>
			</tr>
		</table>
		<h3 style="border: 1px solid black;margin-left:5px;background-color:#58D3F7;padding-left:">Function #8 in Combat.cs</h3>
		<table style="border: 1px solid black;padding:10px;10px;10px;10px;background-color:#FAFAFA;margin-left:20px;width:40%;">
			<tr id="#th">
				<td style="width:20%;background-color:#FAFAFA;">
					<h2 style="background-color:red;border-radius: 8px;background-color: rgba(255, 6, 6, 0.7);">FUNCTION</h2>
				</td>
				<td style="text-align:left;background-color:#FAFAFA;">
					<h3 style="font-style: oblique;">lob_dmgArgs(%client,%type,%col)</h3>
				</td>
			</tr>
			<tr id="#th">
				<td style="width:20%;background-color:#FAFAFA;">
					<h2 style="background-color:green;border-radius: 8px;background-color: rgba(14, 252, 6, 0.7);">RETURNS</h2>
				</td>
				<td style="text-align:left;background-color:#FAFAFA;">
					<h3 style="font-style: oblique;">Boolean</h3>
				</td>
			</tr>
			<tr id="#th">
				<td style="width:20%;background-color:#FAFAFA;">
					<h2 style="background-color:yellow;border-radius: 8px;background-color: rgba(252, 248, 6, 0.7);">DESCRIPTION</h2>
				</td>
				<td style="text-align:left;background-color:#FAFAFA;">
					<h5 style="font-style: oblique;">Support function to do some additional checks to see if we should damage a player object.</h5>
				</td>
			</tr>
		</table>
		<h3 style="border: 1px solid black;margin-left:5px;background-color:#58D3F7;padding-left:">Function #9 in Combat.cs</h3>
		<table style="border: 1px solid black;padding:10px;10px;10px;10px;background-color:#FAFAFA;margin-left:20px;width:40%;">
			<tr id="#th">
				<td style="width:20%;background-color:#FAFAFA;">
					<h2 style="background-color:red;border-radius: 8px;background-color: rgba(255, 6, 6, 0.7);">FUNCTION</h2>
				</td>
				<td style="text-align:left;background-color:#FAFAFA;">
					<h3 style="font-style: oblique;">shortSwordOnHit(%client,%type,%col)</h3>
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
					<h5 style="font-style: oblique;">Handles everything to do with dealing/receiving damage via a Sword.</h5>
				</td>
			</tr>
		</table>
		<h3 style="border: 1px solid black;margin-left:5px;background-color:#58D3F7;padding-left:">Function #10 in Combat.cs</h3>
		<table style="border: 1px solid black;padding:10px;10px;10px;10px;background-color:#FAFAFA;margin-left:20px;width:40%;">
			<tr id="#th">
				<td style="width:20%;background-color:#FAFAFA;">
					<h2 style="background-color:red;border-radius: 8px;background-color: rgba(255, 6, 6, 0.7);">FUNCTION</h2>
				</td>
				<td style="text-align:left;background-color:#FAFAFA;">
					<h3 style="font-style: oblique;">arrowOnHit(%client,%type,%col)</h3>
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
					<h5 style="font-style: oblique;">Handles everything to do with dealing/receiving damage via an Arrow.</h5>
				</td>
			</tr>
		</table>
		<h3 style="border: 1px solid black;margin-left:5px;background-color:#58D3F7;padding-left:">Function #11 in Combat.cs</h3>
		<table style="border: 1px solid black;padding:10px;10px;10px;10px;background-color:#FAFAFA;margin-left:20px;width:40%;">
			<tr id="#th">
				<td style="width:20%;background-color:#FAFAFA;">
					<h2 style="background-color:red;border-radius: 8px;background-color: rgba(255, 6, 6, 0.7);">FUNCTION</h2>
				</td>
				<td style="text-align:left;background-color:#FAFAFA;">
					<h3 style="font-style: oblique;">shortSwordSpecialOnHit(%client,%type,%col)</h3>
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
					<h5 style="font-style: oblique;">Handles everything to do with dealing/receiving damage via the Sword's Special Attack.</h5>
				</td>
			</tr>
		</table>
		<h3 style="border: 1px solid black;margin-left:5px;background-color:#58D3F7;padding-left:">Function #12 in Combat.cs</h3>
		<table style="border: 1px solid black;padding:10px;10px;10px;10px;background-color:#FAFAFA;margin-left:20px;width:40%;">
			<tr id="#th">
				<td style="width:20%;background-color:#FAFAFA;">
					<h2 style="background-color:red;border-radius: 8px;background-color: rgba(255, 6, 6, 0.7);">FUNCTION</h2>
				</td>
				<td style="text-align:left;background-color:#FAFAFA;">
					<h3 style="font-style: oblique;">JavlinOnHit(%client,%type,%col,%hitType)</h3>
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
					<h5 style="font-style: oblique;">Handles everything to do with dealing/receiving damage via a Javlin attack type.</h5>
				</td>
			</tr>
		</table>
		<h3 style="border: 1px solid black;margin-left:5px;background-color:#58D3F7;padding-left:">Function #13 in Combat.cs</h3>
		<table style="border: 1px solid black;padding:10px;10px;10px;10px;background-color:#FAFAFA;margin-left:20px;width:40%;">
			<tr id="#th">
				<td style="width:20%;background-color:#FAFAFA;">
					<h2 style="background-color:red;border-radius: 8px;background-color: rgba(255, 6, 6, 0.7);">FUNCTION</h2>
				</td>
				<td style="text-align:left;background-color:#FAFAFA;">
					<h3 style="font-style: oblique;">gameconnection::healFood(%this,%food,%time)</h3>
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
					<h5 style="font-style: oblique;">This function will set up a client to begin the healing process.</h5>
				</td>
			</tr>
		</table>
		<h3 style="border: 1px solid black;margin-left:5px;background-color:#58D3F7;padding-left:">Function #14 in Combat.cs</h3>
		<table style="border: 1px solid black;padding:10px;10px;10px;10px;background-color:#FAFAFA;margin-left:20px;width:40%;">
			<tr id="#th">
				<td style="width:20%;background-color:#FAFAFA;">
					<h2 style="background-color:red;border-radius: 8px;background-color: rgba(255, 6, 6, 0.7);">FUNCTION</h2>
				</td>
				<td style="text-align:left;background-color:#FAFAFA;">
					<h3 style="font-style: oblique;">gameConnection::stopHealFood(%this)</h3>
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
					<h5 style="font-style: oblique;">Stops a user from healing.</h5>
				</td>
			</tr>
		</table>
		<h3 style="border: 1px solid black;margin-left:5px;background-color:#58D3F7;padding-left:">Function #15 in Combat.cs</h3>
		<table style="border: 1px solid black;padding:10px;10px;10px;10px;background-color:#FAFAFA;margin-left:20px;width:40%;">
			<tr id="#th">
				<td style="width:20%;background-color:#FAFAFA;">
					<h2 style="background-color:red;border-radius: 8px;background-color: rgba(255, 6, 6, 0.7);">FUNCTION</h2>
				</td>
				<td style="text-align:left;background-color:#FAFAFA;">
					<h3 style="font-style: oblique;">gameConnection::rejuvenateHealth(%this)</h3>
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
					<h5 style="font-style: oblique;">A loop that heals a player every 500 milliseconds.</h5>
				</td>
			</tr>
		</table>
	</div>
	</body>
</html>