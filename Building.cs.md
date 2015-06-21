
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
			<h1>Building.cs</h1>
			<p style="margin-top:10px;"><font size="4">This file contains everything to do with bricks. This file also contains the functionality on each border on each town. Lastly, it also contains the functionality for spawning AI's efficiently.</font></p>
			<p><font size="2">Function Guide Formatter -> Building.cs Build Date 06/21/2015</font></p>
			</p>
		</div>
		<h3 style="border: 1px solid black;margin-left:5px;background-color:#58D3F7;padding-left:">Function #1 in Building.cs</h3>
		<table style="border: 1px solid black;padding:10px;10px;10px;10px;background-color:#FAFAFA;margin-left:20px;width:40%;">
			<tr id="#th">
				<td style="width:20%;background-color:#FAFAFA;">
					<h2 style="background-color:red;border-radius: 8px;background-color: rgba(255, 6, 6, 0.7);">FUNCTION</h2>
				</td>
				<td style="text-align:left;background-color:#FAFAFA;">
					<h3 style="font-style: oblique;">serverCmdDropCameraAtPlayer(%client)</h3>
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
					<h5 style="font-style: oblique;">We hook into this function to allow users who are set to Building Mode to toggle the admin orb.</h5>
				</td>
			</tr>
		</table>
		<h3 style="border: 1px solid black;margin-left:5px;background-color:#58D3F7;padding-left:">Function #2 in Building.cs</h3>
		<table style="border: 1px solid black;padding:10px;10px;10px;10px;background-color:#FAFAFA;margin-left:20px;width:40%;">
			<tr id="#th">
				<td style="width:20%;background-color:#FAFAFA;">
					<h2 style="background-color:red;border-radius: 8px;background-color: rgba(255, 6, 6, 0.7);">FUNCTION</h2>
				</td>
				<td style="text-align:left;background-color:#FAFAFA;">
					<h3 style="font-style: oblique;">fxDtsBrick::onPlant(%brick)</h3>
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
					<h5 style="font-style: oblique;">We hook into this function to allow a save file upon load to render bricks such as trees and rocks.</h5>
				</td>
			</tr>
		</table>
		<h3 style="border: 1px solid black;margin-left:5px;background-color:#58D3F7;padding-left:">Function #3 in Building.cs</h3>
		<table style="border: 1px solid black;padding:10px;10px;10px;10px;background-color:#FAFAFA;margin-left:20px;width:40%;">
			<tr id="#th">
				<td style="width:20%;background-color:#FAFAFA;">
					<h2 style="background-color:red;border-radius: 8px;background-color: rgba(255, 6, 6, 0.7);">FUNCTION</h2>
				</td>
				<td style="text-align:left;background-color:#FAFAFA;">
					<h3 style="font-style: oblique;">serverCmdFillCan(%this)</h3>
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
					<h5 style="font-style: oblique;">We hook into this function to disable the use of the fill can add-on unless the user is either an Admin or in Build Mode.</h5>
				</td>
			</tr>
		</table>
		<h3 style="border: 1px solid black;margin-left:5px;background-color:#58D3F7;padding-left:">Function #4 in Building.cs</h3>
		<table style="border: 1px solid black;padding:10px;10px;10px;10px;background-color:#FAFAFA;margin-left:20px;width:40%;">
			<tr id="#th">
				<td style="width:20%;background-color:#FAFAFA;">
					<h2 style="background-color:red;border-radius: 8px;background-color: rgba(255, 6, 6, 0.7);">FUNCTION</h2>
				</td>
				<td style="text-align:left;background-color:#FAFAFA;">
					<h3 style="font-style: oblique;">fillcanprojectile::onCollision(%a,%b,%c,%d,%e,%f,%g)</h3>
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
					<h5 style="font-style: oblique;">We hook into this function to disable the paint projectile from coloring a player object's node, upon collision.</h5>
				</td>
			</tr>
		</table>
		<h3 style="border: 1px solid black;margin-left:5px;background-color:#58D3F7;padding-left:">Function #5 in Building.cs</h3>
		<table style="border: 1px solid black;padding:10px;10px;10px;10px;background-color:#FAFAFA;margin-left:20px;width:40%;">
			<tr id="#th">
				<td style="width:20%;background-color:#FAFAFA;">
					<h2 style="background-color:red;border-radius: 8px;background-color: rgba(255, 6, 6, 0.7);">FUNCTION</h2>
				</td>
				<td style="text-align:left;background-color:#FAFAFA;">
					<h3 style="font-style: oblique;">fxDtsBrick::onPlant(%this)</h3>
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
					<h5 style="font-style: oblique;">We hook into this function to then wait 50 Milliseconds, and call a function that does some logic checks to see if the brick should be planted.</h5>
				</td>
			</tr>
		</table>
		<h3 style="border: 1px solid black;margin-left:5px;background-color:#58D3F7;padding-left:">Function #6 in Building.cs</h3>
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
					<h5 style="font-style: oblique;">We hook into this function to handle the "Zones". This will move a player from the wilderness into a town, and vice-versa.</h5>
				</td>
			</tr>
		</table>
		<h3 style="border: 1px solid black;margin-left:5px;background-color:#58D3F7;padding-left:">Function #7 in Building.cs</h3>
		<table style="border: 1px solid black;padding:10px;10px;10px;10px;background-color:#FAFAFA;margin-left:20px;width:40%;">
			<tr id="#th">
				<td style="width:20%;background-color:#FAFAFA;">
					<h2 style="background-color:red;border-radius: 8px;background-color: rgba(255, 6, 6, 0.7);">FUNCTION</h2>
				</td>
				<td style="text-align:left;background-color:#FAFAFA;">
					<h3 style="font-style: oblique;">fxDtsBrick::onDeath(%a,%b,%c,%d,%e)</h3>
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
					<h5 style="font-style: oblique;">We hook into this function to support the mining system. See the mining skill in LOB/Skills/Mining.cs.</h5>
				</td>
			</tr>
		</table>
		<h3 style="border: 1px solid black;margin-left:5px;background-color:#58D3F7;padding-left:">Function #8 in Building.cs</h3>
		<table style="border: 1px solid black;padding:10px;10px;10px;10px;background-color:#FAFAFA;margin-left:20px;width:40%;">
			<tr id="#th">
				<td style="width:20%;background-color:#FAFAFA;">
					<h2 style="background-color:red;border-radius: 8px;background-color: rgba(255, 6, 6, 0.7);">FUNCTION</h2>
				</td>
				<td style="text-align:left;background-color:#FAFAFA;">
					<h3 style="font-style: oblique;">brickImage::onMount(%a,%b,%c,%d,%e)</h3>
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
					<h5 style="font-style: oblique;">We hook into this function to check if a player is in Build Mode. If so, we will let the player keep the Brick Image in their hand.</h5>
				</td>
			</tr>
		</table>
		<h3 style="border: 1px solid black;margin-left:5px;background-color:#58D3F7;padding-left:">Function #9 in Building.cs</h3>
		<table style="border: 1px solid black;padding:10px;10px;10px;10px;background-color:#FAFAFA;margin-left:20px;width:40%;">
			<tr id="#th">
				<td style="width:20%;background-color:#FAFAFA;">
					<h2 style="background-color:red;border-radius: 8px;background-color: rgba(255, 6, 6, 0.7);">FUNCTION</h2>
				</td>
				<td style="text-align:left;background-color:#FAFAFA;">
					<h3 style="font-style: oblique;">gameConnection::enterZone(%client,%brickName)</h3>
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
					<h5 style="font-style: oblique;">This function handles moving users from 1 zone to another. This will always be from the Wilderness to a Safezone and vice-versa.</h5>
				</td>
			</tr>
		</table>
		<h3 style="border: 1px solid black;margin-left:5px;background-color:#58D3F7;padding-left:">Function #10 in Building.cs</h3>
		<table style="border: 1px solid black;padding:10px;10px;10px;10px;background-color:#FAFAFA;margin-left:20px;width:40%;">
			<tr id="#th">
				<td style="width:20%;background-color:#FAFAFA;">
					<h2 style="background-color:red;border-radius: 8px;background-color: rgba(255, 6, 6, 0.7);">FUNCTION</h2>
				</td>
				<td style="text-align:left;background-color:#FAFAFA;">
					<h3 style="font-style: oblique;">serverCmdSetBrickName(%client,%a,%b,%c,%d,%e,%f,%g)</h3>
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
					<h5 style="font-style: oblique;">Support function which equips the server with a command that users can access to set a brick's name. Used mainly for setting a bot's Home brick.</h5>
				</td>
			</tr>
		</table>
		<h3 style="border: 1px solid black;margin-left:5px;background-color:#58D3F7;padding-left:">Function #11 in Building.cs</h3>
		<table style="border: 1px solid black;padding:10px;10px;10px;10px;background-color:#FAFAFA;margin-left:20px;width:40%;">
			<tr id="#th">
				<td style="width:20%;background-color:#FAFAFA;">
					<h2 style="background-color:red;border-radius: 8px;background-color: rgba(255, 6, 6, 0.7);">FUNCTION</h2>
				</td>
				<td style="text-align:left;background-color:#FAFAFA;">
					<h3 style="font-style: oblique;">spawnNpcsByArea(%areainput)</h3>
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
					<h5 style="font-style: oblique;">Spawns a group of NPCS by the area they are in. The format is set to a brick's name like so: enemySpawn_area_enemyName.</h5>
				</td>
			</tr>
		</table>
		<h3 style="border: 1px solid black;margin-left:5px;background-color:#58D3F7;padding-left:">Function #12 in Building.cs</h3>
		<table style="border: 1px solid black;padding:10px;10px;10px;10px;background-color:#FAFAFA;margin-left:20px;width:40%;">
			<tr id="#th">
				<td style="width:20%;background-color:#FAFAFA;">
					<h2 style="background-color:red;border-radius: 8px;background-color: rgba(255, 6, 6, 0.7);">FUNCTION</h2>
				</td>
				<td style="text-align:left;background-color:#FAFAFA;">
					<h3 style="font-style: oblique;">spawnEnemiesByArea(%areaInput)</h3>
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
					<h5 style="font-style: oblique;">Spawns a group of enemies by the area, see the above function.</h5>
				</td>
			</tr>
		</table>
		<h3 style="border: 1px solid black;margin-left:5px;background-color:#58D3F7;padding-left:">Function #13 in Building.cs</h3>
		<table style="border: 1px solid black;padding:10px;10px;10px;10px;background-color:#FAFAFA;margin-left:20px;width:40%;">
			<tr id="#th">
				<td style="width:20%;background-color:#FAFAFA;">
					<h2 style="background-color:red;border-radius: 8px;background-color: rgba(255, 6, 6, 0.7);">FUNCTION</h2>
				</td>
				<td style="text-align:left;background-color:#FAFAFA;">
					<h3 style="font-style: oblique;">clearNpcsByArea(%areainput)</h3>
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
					<h5 style="font-style: oblique;">Clears NPCS by the area provided.</h5>
				</td>
			</tr>
		</table>
		<h3 style="border: 1px solid black;margin-left:5px;background-color:#58D3F7;padding-left:">Function #14 in Building.cs</h3>
		<table style="border: 1px solid black;padding:10px;10px;10px;10px;background-color:#FAFAFA;margin-left:20px;width:40%;">
			<tr id="#th">
				<td style="width:20%;background-color:#FAFAFA;">
					<h2 style="background-color:red;border-radius: 8px;background-color: rgba(255, 6, 6, 0.7);">FUNCTION</h2>
				</td>
				<td style="text-align:left;background-color:#FAFAFA;">
					<h3 style="font-style: oblique;">Clears Enemies by the area provided.</h3>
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
					<h5 style="font-style: oblique;">Clears Enemies by the area provided.</h5>
				</td>
			</tr>
		</table>
		<h3 style="border: 1px solid black;margin-left:5px;background-color:#58D3F7;padding-left:">Function #17 in Building.cs</h3>
		<table style="border: 1px solid black;padding:10px;10px;10px;10px;background-color:#FAFAFA;margin-left:20px;width:40%;">
			<tr id="#th">
				<td style="width:20%;background-color:#FAFAFA;">
					<h2 style="background-color:red;border-radius: 8px;background-color: rgba(255, 6, 6, 0.7);">FUNCTION</h2>
				</td>
				<td style="text-align:left;background-color:#FAFAFA;">
					<h3 style="font-style: oblique;">spawnAiPlayerOnBrick(%brick)</h3>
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
					<h5 style="font-style: oblique;">This function handles spawning AI players onto their home brick.</h5>
				</td>
			</tr>
		</table>
		<h3 style="border: 1px solid black;margin-left:5px;background-color:#58D3F7;padding-left:">Function #16 in Building.cs</h3>
		<table style="border: 1px solid black;padding:10px;10px;10px;10px;background-color:#FAFAFA;margin-left:20px;width:40%;">
			<tr id="#th">
				<td style="width:20%;background-color:#FAFAFA;">
					<h2 style="background-color:red;border-radius: 8px;background-color: rgba(255, 6, 6, 0.7);">FUNCTION</h2>
				</td>
				<td style="text-align:left;background-color:#FAFAFA;">
					<h3 style="font-style: oblique;">fxDtsBrick::okToPlant(%this)</h3>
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
					<h5 style="font-style: oblique;">Checks wether or not a brick should be planted.</h5>
				</td>
			</tr>
		</table>
	</div>
	</body>
</html>