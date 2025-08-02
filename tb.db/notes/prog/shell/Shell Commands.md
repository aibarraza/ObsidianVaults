#### ZSH
sed -i '' '84,$s/\\\ / /g' dailyBackupIncluder

		sed # Stream editor  
		-i '' # In-place edit (macOS style)  
		'84,$ # Start at line 84 and go to end of file ($)  
		s/\\\ / /g' # The same substitution as before  
		dailyBackupIncluder # Target file  


