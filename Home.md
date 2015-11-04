Welcome to the minesweeper wiki!

`public int calculateHighScore(Field field){```
		`int score = 0;`
		`int aTiles = 100;`
		`int bMines = 10;`
		`int cTime = 600000;`
		
		`int tiles = field.getHeight() * field.getWidth();`
		`int mines = field.getMines();`
		`// int time = timePassed;`
		
		`//score = (aTiles / tiles) * (bMines * mines) * (cTime / time);`
		
		`return score;`
	`}`
	
		`public void exposeAll() {`
		`for (int y = 0; y < this.height; y++){`
			`for (int x = 0; x < this.width; x++){`
				`tileArray[x][y].setVisible(true);`
			`}`
		`}`
	`}`