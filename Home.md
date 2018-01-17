Welcome to the TicTacToe wiki!
-----------------------------------

import java.awt.BorderLayout;
import java.awt.Color;
import java.awt.Container;
import java.awt.Font;
import java.awt.GridLayout;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;
import java.awt.event.MouseEvent;
import java.awt.event.MouseListener;
import java.util.ArrayList;

import javax.swing.BorderFactory;
import javax.swing.JButton;
import javax.swing.JFrame;
import javax.swing.JLabel;
import javax.swing.JMenu;
import javax.swing.JMenuBar;
import javax.swing.JMenuItem;
import javax.swing.JPanel;
import javax.swing.SwingUtilities;

public class TicTacToeNEWGUI2 extends JFrame implements MouseListener, ActionListener {
		
		// will extend/inherit the functions that are already defined in JPanel
		//Implements abstract methods from the interface, ActionListener to override them

		private static int[] guide = {2,2,1,2,2,3,3,2,2,1}; 
		// optimal choices made to decrease the amount of time taken for first move of MinimaxSearch algorithm.
    
		private static int move = 0; 
		// counts the number of moves taken by AI to determine how many hints will be used.
		// if move == 0, will set the seed on a random coordinate chosen from guide[].
    
		private static boolean hint = true; 
		// if (hint), heuristic evaluation will be executed.
		//   if (!hint), it will not be executed.
      		
        JButton[][] buttons; 
        JButton stepbutton; 
        // shows each seed placed by each side on one click. shows step by step. 

        private String turn = "X"; // variable for determining whether it is the turn of O or X.
        private String Winner = "";
        
        JPanel gameboard; 
        JLabel message; 
        private int gamemode = -1; // variable for storing the Difficulty for player 1  
        private int gamemode2 = -1; // variable for storing the Difficulty for player 2
        private boolean gameover = false;
        private boolean show = false;
        private String case1 = "";
        private String case2 = "";

        		//constructor
			public TicTacToeNEWGUI2() {

							  JMenuBar mb = new JMenuBar(); 
                               JMenuItem[] menuItem1 = new JMenuItem[2]; // Mode 
                               JMenuItem[] menuItem2 = new JMenuItem[4]; // Difficulty for player 1                                                  
                               JMenuItem[] menuItem3 = new JMenuItem[2]; // Execute 
                               JMenuItem[] menuItem4 = new JMenuItem[4]; // Difficulty for player 2
                                
                               JMenu ModeMenu = new JMenu ("Mode");                // Mode 
                               JMenu DifficultyMenu = new JMenu("AI1-Difficulty"); // Difficulty for player 1 
                               JMenu DifficultyMenu2 = new JMenu("AI2-Difficulty"); // Difficulty for player 1 
                                
                               JMenu ExecuteMenu = new JMenu("Execute"); // Execute 

                               String[] ModeitemTitle = {"AI Vs. Player(you)", "AI Vs. AI"}; 
                               //set titles of the items as: “AI VS. Player”, ”AI Vs. AI”

                               String[] DifficultyitemTitle = {"Beginner", "Intermediate", "Hard", "Crazy"};
                               //set titles of the items as: “Beginner”, ”Intermediate”, "Hard", ”Difficult” 

                               String[] DifficultyitemTitle2 = {"Beginner2", "Intermediate2", "Hard2", "Crazy2"}; 

                               String[] ExecuteTitle = {"AI Play", "Play Again"}; 
                                
                               for (int i = 0; i< menuItem1.length ; i ++) { 
                                                menuItem1[i] = new JMenuItem(ModeitemTitle[i]); 
                                                menuItem1[i].addActionListener(this); 
                                                // add ActionListener to all areas that requires a detection by the computer.
                                                // in this case, ActionListener was added, since any action detected in this menu will need to be reported to ActionListener

                                                ModeMenu.add(menuItem1[i]); 
                                                // menu = the line in which contains "AI mode" and "difficulty".
                                                // insert the menu items under menu.
                               } 
                                
                               for (int j = 0; j < menuItem2.length; j++) { 
                                                menuItem2[j] = new JMenuItem(DifficultyitemTitle[j]); 
                                                menuItem2[j].addActionListener(this); 
                                                DifficultyMenu.add(menuItem2[j]); 
                                                //Do the same as above for Difficulty 
                               } 

                              for (int j = 0; j < menuItem4.length; j++) { 
                                        menuItem4[j] = new JMenuItem(DifficultyitemTitle2[j]); 
                                        menuItem4[j].addActionListener(this); 
                                       
                                        DifficultyMenu2.add(menuItem4[j]); 
                                        //Do the same for Difficulty 
                               } 
                                
                               for (int j = 0; j < menuItem3.length; j++) { 
                                                menuItem3[j] = new JMenuItem(ExecuteTitle[j]); 
                                                menuItem3[j].addActionListener(this); 
                                                ExecuteMenu.add(menuItem3[j]); 
                                                //Do the same for Execute 
                               } 
                              
                                
                               ModeMenu.addSeparator();// Separates the "items" and the "exit" 
                               JMenuItem exititem = new JMenuItem("Exit"); // add “exit to the menu bar”
                               exititem.addActionListener(this); 
                               ModeMenu.add(exititem); 
                               mb.add(ModeMenu); // add menu titles to the menu bar
                               mb.add(DifficultyMenu); 
                               mb.add(DifficultyMenu2); 
                               mb.add(ExecuteMenu); 
                               setJMenuBar(mb); // sets menu bar for this frame
                                
                               buttons = new JButton[5][5];// construct game board with size of 5*5 with buttons in each grid
                               
                               message = new JLabel("                              "); 
                                
                               message.setFont(new Font("Serif", Font.BOLD, 16)); 
                               message.setForeground(new Color(0, 153, 0)); 
                               // can type the RGB combination to choose the color of the text that appears in the message board. 
                               
                               message.setBorder(BorderFactory.createEmptyBorder(2, 3, 4, 5));// create an empty space for the message 
                                
                               setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE); 
                               setSize(450, 450); 
                                
                               gameboard = new JPanel(); 
                               
                               gameboard.setLayout(new GridLayout(5, 5, 5, 5)); 
                               // use GridLayout (adequate for Tic Tac Toe game board), separate the Layout into 4 different sections
                               // GradLayout with 5 rows, 5 columns with 5 horizontal gap and 5 vertical gap
                               
                               Font f = new Font("Dialog", Font.ITALIC, 25); 
                            // select the font

                               for (int i = 0; i <5; i++) { 
                                                for (int j = 0; j < 5; j++) { 
                                        			// sets the buttons with index [0][0] ~ [5][5]

                                    				buttons[i][j] =  new JButton(" "); // creates buttons with empty label
                                    				buttons[i][j].setFont(f); // sets the font of the labels within buttons
                                    				buttons[i][j].addMouseListener(this); 
                                    				//MouseListener will perceive action from this class (game board)
                                    				gameboard.add(buttons[i][j]); // adds the buttons to the panel
                                                                 } 
                                                } 
                               stepbutton = new JButton("Step"); 
                               stepbutton.addActionListener(this); 
                               Container cp = getContentPane(); 
                               // create a variable cp that contains the default ContentPane of the frame
                               cp.setLayout(new BorderLayout()); 
                               // divide default pane into 2 by using BorderLayout: 1 for game board, 1 for message board
                               // BorderLayout: Layout in which there are 5 regions on the panel (refer to the image)
                               // divides the panel by only using the center and the line end region of the default layout.
                               cp.add(gameboard, BorderLayout.CENTER); 
                               // insert gameboard on the center part of the panel
                               cp.add(message, BorderLayout.EAST); 
                               // insert messageboard on the line end part of the panel
                               cp.add(stepbutton, BorderLayout.SOUTH); 
                               // set the stepbutton on the south border layout of the frame
                              
                               setVisible(true); 
						
		}
		
			public void mouseEntered(MouseEvent e) {
				
			}
			
			public void mouseExited(MouseEvent e) {
				
			}
			
			public void mouseClicked(MouseEvent e) {
				
			}
				
			public void mousePressed(MouseEvent e) {
				// set the seed on the button that the human player clicked.
				// works only when human vs. ai player
				
				if (gamemode == -1) {
					message.setText("Please select the difficulty level.");
				}else{

			for (int i = 0; i < 5; i++) {
			for (int j = 0; j < 5; j++) {
				if (e.getSource() == buttons[i][j] && buttons[i][j].getText().equals(" ") == true) {
					if (turn == "X") {
						buttons [i][j].setText("X");
						turn = "O";
						
					CheckWin("X", i, j);
						}
					}
				}
			}
		}
	}
			
			public void mouseReleased(MouseEvent e) {
				
				if (gamemode == -1) {
					message.setText("Please select the difficulty level.");
					
				}else{
					
				try {
					Thread.sleep(1000);
				}catch(InterruptedException e1) {
					System.out.println(e1.getMessage());
				}
				//a method that delays the processing.
				//a short delay or a sequential processing impact is a characteristic of an AI-incorporated game, since it makes the AI appear thinking before it moves its seed.  
				//since all algorithms will show this impact, once they are executed, the delay method is refactored to here.
		
				if(!gameover) {
					switch(gamemode) {
					case 1: 
						RandomMove();
						break;
						
					case 2:
						HeuristicEvaluation();
						break;
						
					case 3: 
						MiniMaxSearch();
						break;
						
					case 4:
						MiniMaxSearchAB();
						break;
					}
				}else{
                        switch(gamemode2) { 
                         case 1: 
                                           
                                          RandomMove(); 
                                          break; 
                                           
                         case 2: 
                                          HeuristicEvaluation(); 
                                          break; 
                                           
                         case 3: 
                                          MiniMaxSearch(); 
                                          break; 
                                          
                         case 4: 
                                          MiniMaxSearchAB(); 
                                          break; 
                                 } 
                         } 
                } 
} 

			public void actionPerformed (ActionEvent e) {
				
                if (gamemode == -1) { 
                    message.setText("Please select the difficulty level."); 
                } 
   
                String cmd = e.getActionCommand(); 
			                
                switch(cmd) { 
   
                case "Beginner": 
                				case1 = "Beginner";
                            gamemode = 1; 
                            break; 
                             
                case "Intermediate": 
                				case1 =  "Intermediate";                          
                				gamemode = 2; 
                            break; 
                             
                case "Hard": 
                				case1 = "Hard";
                            gamemode = 3; 
                            break; 
                             
                case "Crazy": 
                				case1 = "Crazy"; 
                            gamemode = 4; 
                            break; 
                            
                case "Beginner2": 
    							case2 = "Beginner2";
    							gamemode2 = 1; 
    							break; 
                     
                case "Intermediate2": 
    							case2 =  "Intermediate2";                          
    							gamemode2 = 2; 
    							break; 
                             
                case "Hard2": 
    							case2 = "Hard2";
    							gamemode2 = 3; 
    							break; 
                             
                case "Crazy2": 
    							case2 = "Crazy2"; 
    							gamemode2 = 4; 
    							break;  
                    
                case "AI Play": 
                            AIPlay20(); 
                            break; 
                case "Play Again": 
                				resetWindow(); 
                            break; 
                case "Step": 
                            step(); 
                            break; 
                case "Exit": 
                				System.exit(0); 
                				break; 
                } 
                
                if (case2.equals("") == false && show == false) {
                			message.setText(case1 + " Vs. " + case2);
           		// display the "Vs." text after case2 has been chosen

                			show = true;
                			// prevents if "Vs. " statement from being constantly executed when actionperformed is called.
                			// once the execution flow enters the if statement, show will be set to true; the next time the execution flow 
                			// tries to enter the if statement, it will not satisfy the condition, since show will be updated as true.
                }
			}
			
			private void step(){ 
			
			if (gamemode == -1) { 
			message.setText("Please select the difficulty level."); 
			}else{ 
			
			//delay the processing, thus create a sequential processing impact, which creates a gamificiation impact 
			//decided to refactor the delaying method to here, since all algorithms have this method 
			//System.out.println(turn + " "+gamemode+" "+gamemode2+ " "+gameover); // X 2 3
			if(!gameover) { 
			
			if(turn.equals("X")) 
			{ 
			   switch(gamemode) { 
			   case 1: 
			                     
			                    RandomMove(); 
			                    break; 
			                     
			   case 2: 
			                    HeuristicEvaluation(); 
			                    break; 
			                     
			   case 3: 
			                    MiniMaxSearch(); 
			                    break; 
			                     
			   case 4: 
					            MiniMaxSearchAB(); 
					            break; 
			   } 
			}else{
			
			 //System.out.println(gamemode2);
			 switch(gamemode2) { 
			   case 1: 
			                    RandomMove(); 
			                    break; 
			                     
			   case 2: 
			                    HeuristicEvaluation(); 
			                    break; 
			                     
			   case 3: 
			                    MiniMaxSearch(); 
			                    break; 
			   case 4: 
			                    MiniMaxSearchAB(); 
			                    break; 
			           } 
			   } 
			} 
			}
			} 
			
			private void AIPlay() { 
			if (gamemode == -1) { 
			message.setText("Please select the difficulty level."); 
			
			}else { 
			   
			//delay the processing, thus create a sequential processing impact, which creates a gamificiation impact 
			//decided to refactor the delaying method to here, since all algorithms have this method 
			
			while(!gameover) { 
			
			   
			if(turn.equals("X")) 
			{ 
			   switch(gamemode) { 
			   case 1: 
			                    RandomMove(); 
			                    break; 
			                     
			   case 2: 
			                    HeuristicEvaluation(); 
			                    break; 
			                     
			   case 3: 
			                    MiniMaxSearch(); 
			                    break; 
			                    
			   case 4: 			MiniMaxSearchAB();
								break;
                 
			   } 
			}else{ 
			  switch(gamemode2) { 
			   case 1: 
			                    RandomMove(); 
			                    break; 
			                     
			   case 2: 
			                    HeuristicEvaluation(); 
			                    break; 
			                     
			   case 3: 
			                    MiniMaxSearch(); 
			                    break; 
			                    
			   case 4: 			MiniMaxSearchAB();
			   					break;
			   			} 
					} 
				}	 
			} 
			}
			
			private void AIPlay20(){ 
				int countNOM = 0;
					for (int i = 0; i < 1; i++) {
						countNOM = 0;
						AIPlay();
						for (int j = 0; j < 5; j++) {
							for (int k = 0; k < 5; k++) {
								if(buttons[j][k].getText().equals(Winner)) {
									countNOM++;
								}
							}
					}
						System.out.println("NOM"+ i + ": " + countNOM + " seed: " + Winner);
						
	                    // clear all marks and message. 
//	                    for (int i1 = 0; i1 < 5; i1++){ 
//	                       for (int j1 = 0; j1 < 5; j1++){ 
//	                          buttons [i1][j1].setText(" "); 
//	                       } 
//	                    }
	            // set message 
	           message.setText("                              "); 
	            
	           // reset the variables. 
	           gameover = false; 
	           show = false;
//	           gamemode = -1; 
//	           gamemode2 = -1; 
//	           case1 = "";
//	           case2 = "";
	           turn = "X";
	           Winner = "";
					}
				}
			

			//reset the board to restart the game.
			private void resetWindow(){ 
			                    // clear all marks and message. 
			                    for (int i = 0; i <5; i++){ 
			                       for (int j = 0; j < 5; j++){ 
			                          buttons [i][j].setText(" "); 
			                       } 
			                    }
			            // set message 
			           message.setText("                              "); 
			            
			           // reset the variables. 
			           gameover = false; 
			           show = false;
			           gamemode = -1; 
			           gamemode2 = -1; 
			           case1 = "";
			           case2 = "";
			           turn = "X";
			    } 
			
			//		public void ActionPerformer(ActionEvent e) {
			//			// abstract method of ActionListener 사용자가 화면에 무슨짓을 할때 이 함수가 불려진다
			//			// 원하는 액션을 했을 때마다 어떻게 돌아가는지 기술하면 된다.
			//			
			//			for (int i = 0; i < 5; i++) {
			//				for (int j = 0; j < 5; j++) {
			//					if (e.getSource() == buttons[i][j] && buttons[i][j].getText().equals(" ")==true) {
			//						if (turn == "X") {
			//							buttons [i][j].setText("X");
			//							turn = "O";
			//							
			//						checkWin("X", i, j);
			//						
			//							}
			//						}
			//					}
			//				}
			//			
			//		}
					
			//Algorithm #1: Random Move
			public void RandomMove(){
					
			//			1st try for delaying with for loop
			//			for (int i = 0; i<1000000000; i++) {
			//			for (int j = 0; j<1000000000; j++) {
			//			for (int k = 0; k<1; k++) {
			//			}
			//			}
			//			}
						
						int CoX = 0;
						int CoY = 0;
						
						//randomly choose the number from 0 to 4 (index range) for x and y coordinates
						do {
								CoX = (int) (Math.random()*5);
								CoY = (int) (Math.random()*5);
								
							}while (buttons[CoX][CoY].getText().equals("X") || buttons[CoX][CoY].getText().equals("O"));
						
						
						buttons[CoX][CoY].setText(turn);
						// sets the seed on the grid according to the function 
						CheckWin(turn, CoX, CoY);
						
						if (turn == "O") {
							turn = "X";
							// change to the opponent's turn
						}else {
							turn = "O";
						}
						
						}
					
			//Algorithm #2: Heuristic Evaluation
			public void HeuristicEvaluation() {
						//take the return value of "evaluate line" and stores them in an array.
						//among the elements within the array, chooses the greatest score, and place the seed on the first one found.
						
						int CoX = -1;
						int CoY = -1;
						
						int[] scores = new int[28];
						//create an array that will store the scores for each line (row, column, left & right diagonal) on the game board.
						
						scores[0] = EvaluateLineHeuristic("O", 0, 0, 0, 1, 0, 2, 0, 3);
						scores[1] = EvaluateLineHeuristic("O", 0, 1, 0, 2, 0, 3, 0, 4);
						
						scores[2] = EvaluateLineHeuristic("O", 1, 0, 1, 1, 1, 2, 1, 3);
						scores[3] = EvaluateLineHeuristic("O", 1, 1, 1, 2, 1, 3, 1, 4);
						
						scores[4] = EvaluateLineHeuristic("O", 2, 0, 2, 1, 2, 2, 2, 3);
						scores[5] = EvaluateLineHeuristic("O", 2, 1, 2, 2, 2, 3, 2, 4);
						
						scores[6] = EvaluateLineHeuristic("O", 3, 0, 3, 1, 3, 2, 3, 3);
						scores[7] = EvaluateLineHeuristic("O", 3, 1, 3, 2, 3, 3, 3, 4);
						
						scores[8] = EvaluateLineHeuristic("O", 4, 0, 4, 1, 4, 2, 4, 3);
						scores[9] = EvaluateLineHeuristic("O", 4, 1, 4, 2, 4, 3, 4, 4);	
						// rows
						
						scores[10] = EvaluateLineHeuristic("O", 0, 0, 1, 0, 2, 0, 3, 0);
						scores[11] = EvaluateLineHeuristic("O", 1, 0, 2, 0, 3, 0, 4, 0);
			
						scores[12] = EvaluateLineHeuristic("O", 0, 1, 1, 1, 2, 1, 3, 1);
						scores[13] = EvaluateLineHeuristic("O", 1, 1, 2, 1, 3, 1, 4, 1);
						
						scores[14] = EvaluateLineHeuristic("O", 0, 2, 1, 2, 2, 2, 3, 2);
						scores[15] = EvaluateLineHeuristic("O", 1, 2, 2, 2, 3, 2, 4, 2);
						
						scores[16] = EvaluateLineHeuristic("O", 0, 3, 1, 3, 2, 3, 3, 3);
						scores[17] = EvaluateLineHeuristic("O", 1, 3, 2, 3, 3, 3, 4, 3);
						
						scores[18] = EvaluateLineHeuristic("O", 0, 4, 1, 4, 2, 4, 3, 4);
						scores[19] = EvaluateLineHeuristic("O", 1, 4, 2, 4, 3, 4, 4, 4);
			
						scores[20] = EvaluateLineHeuristic("O", 0, 4, 1, 3, 2, 2, 3, 1);
						scores[21] = EvaluateLineHeuristic("O", 1, 3, 2, 2, 3, 1, 4, 0);
						
						//right-left diagonal
						scores[22] = EvaluateLineHeuristic("O", 0, 0, 1, 1, 2, 2, 3, 3);
						scores[23] = EvaluateLineHeuristic("O", 1, 1, 2, 2, 3, 3, 4, 4);
						
						scores[24] = EvaluateLineHeuristic("O", 0, 1, 1, 2, 2, 3, 3, 4);
						scores[25] = EvaluateLineHeuristic("O", 1, 0, 2, 1, 3, 2, 4, 3);
						
						scores[26] = EvaluateLineHeuristic("O", 3, 0, 2, 1, 1, 2, 0, 3);
						scores[27] = EvaluateLineHeuristic("O", 4, 1, 3, 2, 2, 3, 1, 4);
							
						int[] scores1 = new int[28];
					
						scores1[0] = EvaluateLineHeuristic("X", 0, 0, 0, 1, 0, 2, 0, 3);
						//first row	
						scores1[1] = EvaluateLineHeuristic("X", 0, 1, 0, 2, 0, 3, 0, 4);
						
						scores1[2] = EvaluateLineHeuristic("X", 1, 0, 1, 1, 1, 2, 1, 3);
						scores1[3] = EvaluateLineHeuristic("X", 1, 1, 1, 2, 1, 3, 1, 4);
						
						scores1[4] = EvaluateLineHeuristic("X", 2, 0, 2, 1, 2, 2, 2, 3);
						scores1[5] = EvaluateLineHeuristic("X", 2, 1, 2, 2, 2, 3, 2, 4);
						
						scores1[6] = EvaluateLineHeuristic("X", 3, 0, 3, 1, 3, 2, 3, 3);
						scores1[7] = EvaluateLineHeuristic("X", 3, 1, 3, 2, 3, 3, 3, 4);
						
						scores1[8] = EvaluateLineHeuristic("X", 4, 0, 4, 1, 4, 2, 4, 3);
						scores1[9] = EvaluateLineHeuristic("X", 4, 1, 4, 2, 4, 3, 4, 4);	
						// rows
						
						scores1[10] = EvaluateLineHeuristic("X", 0, 0, 1, 0, 2, 0, 3, 0);
						scores1[11] = EvaluateLineHeuristic("X", 1, 0, 2, 0, 3, 0, 4, 0);
			
						scores1[12] = EvaluateLineHeuristic("X", 0, 1, 1, 1, 2, 1, 3, 1);
						scores1[13] = EvaluateLineHeuristic("X", 1, 1, 2, 1, 3, 1, 4, 1);
						
						scores1[14] = EvaluateLineHeuristic("X", 0, 2, 1, 2, 2, 2, 3, 2);
						scores1[15] = EvaluateLineHeuristic("X", 1, 2, 2, 2, 3, 2, 4, 2);
						
						scores1[16] = EvaluateLineHeuristic("X", 0, 3, 1, 3, 2, 3, 3, 3);
						scores1[17] = EvaluateLineHeuristic("X", 1, 3, 2, 3, 3, 3, 4, 3);
						
						scores1[18] = EvaluateLineHeuristic("X", 0, 4, 1, 4, 2, 4, 3, 4);
						scores1[19] = EvaluateLineHeuristic("X", 1, 4, 2, 4, 3, 4, 4, 4);
			
						scores1[20] = EvaluateLineHeuristic("X", 0, 4, 1, 3, 2, 2, 3, 1);
						scores1[21] = EvaluateLineHeuristic("X", 1, 3, 2, 2, 3, 1, 4, 0);
						
						//right-left diagonal
						scores1[22] = EvaluateLineHeuristic("X", 0, 0, 1, 1, 2, 2, 3, 3);
						scores1[23] = EvaluateLineHeuristic("X", 1, 1, 2, 2, 3, 3, 4, 4);
						
						scores1[24] = EvaluateLineHeuristic("X", 0, 1, 1, 2, 2, 3, 3, 4);
						scores1[25] = EvaluateLineHeuristic("X", 1, 0, 2, 1, 3, 2, 4, 3);
						
						scores1[26] = EvaluateLineHeuristic("X", 3, 0, 2, 1, 1, 2, 0, 3);
						scores1[27] = EvaluateLineHeuristic("X", 4, 1, 3, 2, 2, 3, 1, 4);
						
						int [][] lines = { 
								
								{0, 0, 0, 1, 0, 2, 0, 3},
								{1, 0, 2, 0, 3, 0, 4, 0},
								
								{1, 0, 1, 1, 1, 2, 1, 3},
								{1, 1, 1, 2, 1, 3, 1, 4},
								
								{2, 0, 2, 1, 2, 2, 2, 3},
								{2, 1, 2, 2, 2, 3, 2, 4},
								
								{3, 0, 3, 1, 3, 2, 3, 3},
								{3, 1, 3, 2, 3, 3, 3, 4},
								
								{4, 0, 4, 1, 4, 2, 4, 3},
								{4, 1, 4, 2, 4, 3, 4, 4},
			
								{0, 0, 1, 0, 2, 0, 3, 0},
								{1, 0, 2, 0, 3, 0, 4, 0},
			
								{0, 1, 1, 1, 2, 1, 3, 1},
								{1, 1, 2, 1, 3, 1, 4, 1},
								
								{0, 2, 1, 2, 2, 2, 3, 2},
								{1, 2, 2, 2, 3, 2, 4, 2},
							
								{0, 3, 1, 3, 2, 3, 3, 3},
								{1, 3, 2, 3, 3, 3, 4, 3},
								
								{0, 4, 1, 4, 2, 4, 3, 4},
								{1, 4, 2, 4, 3, 4, 4, 4},
			
								{0, 4, 1, 3, 2, 2, 3, 1},
								{1, 3, 2, 2, 3, 1, 4, 0},
								
								{0, 0, 1, 1, 2, 2, 3, 3},
								{1, 1, 2, 2, 3, 3, 4, 4},
								
								{0, 1, 1, 2, 2, 3, 3, 4},
								{1, 0, 2, 1, 3, 2, 4, 3},
								
								{3, 0, 2, 1, 1, 2, 0, 3},
								{4, 1, 3, 2, 2, 3, 1, 4}
			                    
						}; 
			
						int bestMove = -1;
						int index = -1;
									
						for (int i = 0; i <= 27; i++) {
						
							if (scores[i] > bestMove) {
								
								bestMove = scores[i];
								index = i;
								
							} 
						}
						
						int bestMove1 = -1;
						int index1 = -1;
									
						for (int i = 0; i <= 27; i++) {
						
							if (scores1[i] > bestMove1) {
								
								bestMove1 = scores1[i];
								index1 = i;
								
							} 
						}

						if(turn.equals("O"))
						{
							if ( bestMove > 0) {
						
								for (int i = 0; i < lines[0].length; i = i+2) {
									if (buttons[lines[index][i]] 
											[lines[index][i+1]].getText().equals(" "))
									{
										
										CoX = lines [index][i];
										CoY = lines[index][i+1];
										break;
										
									}
								}
							}else { 
								
								if (bestMove1 > 0) {
									
									for (int i = 0; i < lines[0].length; i = i+2) {
										if (buttons[lines[index1][i]] 
												[lines[index1][i+1]].getText().equals(" "))
										{
											
											CoX = lines [index1][i];
											CoY = lines[index1][i+1];
											break;
											
										}
									}
								}else {
									do {
										CoX = (int) (Math.random()*5);
										CoY = (int) (Math.random()*5);
										
									}while(buttons[CoX][CoY].getText().equals("O") || buttons[CoX][CoY].getText().equals("X"));
									
								}
							}
						}else {
							// the logic for "X"
							if ( bestMove1 > 0) {
								
								for (int i = 0; i < lines[0].length; i = i+2) {
									if (buttons[lines[index1][i]] 
											[lines[index1][i+1]].getText().equals(" "))
									{
										
										CoX = lines [index1][i];
										CoY = lines[index1][i+1];
										break;
										
									}
								}
								//System.out.println("index: "+index+" bestMove: "+bestMove+" "+CoX+","+CoY);
							}else { 
								
								if (bestMove > 0) {
									
									for (int i = 0; i < lines[0].length; i = i+2) {
										if (buttons[lines[index][i]] 
												[lines[index][i+1]].getText().equals(" "))
										{
											
											CoX = lines [index][i];
											CoY = lines[index][i+1];
											break;
											
										}
									}
								}else {
									do {
										CoX = (int) (Math.random()*5);
										CoY = (int) (Math.random()*5);
										
									}while(buttons[CoX][CoY].getText().equals("O") || buttons[CoX][CoY].getText().equals("X"));
									
								}
							}

						}	
						
						//System.out.println("Heuristic  "+ turn+" "+CoX+" "+CoY);
						buttons[CoX][CoY].setText(turn);
										
						CheckWin(turn, CoX, CoY);
						
						if(turn.equals("O"))
						{
							turn = "X";  // change to the opponent's turn
						}else {
							turn = "O";
						}
						
				}
						
				public int EvaluateLineHeuristic(
								
								String turn,
								int row1, int col1,
								int row2, int col2,
								int row3, int col3,
								int row4, int col4
								
								){
						
							//returns the score for each "line".
							
						String marks[] = new String [4];
						
						marks[0] = buttons[row1][col1].getText();
						marks[1] = buttons[row2][col2].getText();
						marks[2] = buttons[row3][col3].getText();
						marks[3] = buttons[row4][col4].getText();
						
						int counter = 0;
						int counterEmpty = 0;
						int score = 0; 
						
						for (int i = 0; i < 4; i++) {
								
								if (marks[i].equals(turn)) {
									counter++;
								}
								if (marks[i].equals(" ")) {
									counterEmpty++;
								}
								
								if (counterEmpty == 4) {
									score = 1;
								}if (counterEmpty == 3 && counter == 1) {
									score += 5;
								}if (counterEmpty == 2 && counter == 2) {
									score += 15;
								}if (counterEmpty == 1 && counter == 3) {
									score += 25;
								}if (counter == 4) {
									score += 35;
								}
								// if there is x in any line, the score will be computed to 0.
						}
						return score;
						}
			
			//Algorithm #3: MiniMaxSearch
			public void MiniMaxSearch(){ 
			                           int CoX = -1; 
			                           int CoY = -1; 
			                                // MiniMax Logic Start 
			
			                             int[] result = MiniMax(2, turn); 
			
			                             CoX = result[1]; // 0 is for the score 
			                             CoY = result[2]; 
			                             buttons[CoX][CoY].setText(turn); 
			                             CheckWin(turn,CoX, CoY); 
			                             if(turn.equals("O")) 
			                                  {         
			                                          turn = "X"; 
			                                          // change  to the opponent's turn 
			                                  }else{ 
			                                         turn = "O"; 
			                                          // change  to the opponent's turn 
			                                  } 
			                } 
						
				//1 - a function that returns the best move
				private int[] MiniMax(int depth, String player){ 
					
			                    ArrayList<int[]> nextMoves = getMoves(); 
			                     
			                    int bestScore = (player.equals("O"))? Integer.MIN_VALUE : Integer.MAX_VALUE; 
			                     
			                  int currentScore; 
			                  int bestRow = -1; 
			                  int bestCol = -1; 
			             
			                  if (nextMoves.isEmpty() || depth == 0) { 
			                     // Gameover or depth reached, evaluate score 
			                     bestScore = evaluate(); 
			                     
			                  }else { 
			                     for (int[] move : nextMoves) { 
			                        // Try this move for the current "player" 
			                        buttons[move[0]][move[1]].setText(player); 
			                        if (player.equals("O")) {  // "O" (computer) is maximizing player 
			                           currentScore = MiniMax(depth - 1, "X")[0]; 
			                           if (currentScore > bestScore) { 
			                              bestScore = currentScore; 
			                              bestRow = move[0]; 
			                              bestCol = move[1]; 
			                           } 
			                        } else {  // "X" is minimizing player 
			                           currentScore = MiniMax(depth - 1, "O")[0]; 
			                           if (currentScore < bestScore) { 
			                              bestScore = currentScore; 
			                              bestRow = move[0]; 
			                              bestCol = move[1]; 
			                           } 
			                        } 
			                        // Undo move 
			                        buttons[move[0]][move[1]].setText(" "); 
			                     } 
			                  } 
//			                  System.out.println(depth+"|"+player+"|"+bestScore+"|"+bestRow+"|"+bestCol); 
			                  //System.out.println("depth: "+ depth+" player "+player +" "+bestScore+" "+bestRow+" "+bestCol); 
			                  return new int[] {bestScore, bestRow, bestCol}; 
			            } 
			
				//2 - a function that returns a list of empty spaces within the game board
				private ArrayList<int[]> getMoves()
			                { 
			                        ArrayList<int[]> nextMoves = new ArrayList<int[]>(); 
			                         
			                        if (hasWon("O") || hasWon("X")) { 
			                       //         System.out.println("hasWon"); 
			                         return nextMoves;   // return empty list 
			                      }
			                         
			                         // Search for empty cells and add to the List 
			                      for (int row = 0; row < buttons.length; ++row) { 
			                         for (int col = 0; col < buttons[0].length; ++col) { 
			                            if (buttons[row][col].getText().equals(" ")) { 
			                               nextMoves.add(new int[] {row, col}); 
			                            } 
			                         } 
			                      } 
			                  return nextMoves; 
			                } 
			   
				//5 - a function that returns the score...?
				private int evaluate(){ 
			                        int scores = 0; 
			                        scores += EvaluateLineMiniMax(0,0,0,1,0,2,0,3); // row 0 -1 
			                        scores += EvaluateLineMiniMax(0,1,0,2,0,3,0,4); // row 0 -2 
			                        scores += EvaluateLineMiniMax(1,0,1,1,1,2,1,3); // row 1 -1 
			                        scores += EvaluateLineMiniMax(1,1,1,2,1,3,1,4); // row 1 -2 
			                        scores += EvaluateLineMiniMax(2,0,2,1,2,2,2,3); // row 2 -1 
			                        scores += EvaluateLineMiniMax(2,1,2,2,2,3,2,4); // row 2 -2 
			                        scores += EvaluateLineMiniMax(3,0,3,1,3,2,3,3); // row 3 -1 
			                        scores += EvaluateLineMiniMax(3,1,3,2,3,3,3,4); // row 3 -2 
			                        scores += EvaluateLineMiniMax(4,0,4,1,4,2,4,3); // row 4 -1 
			                        scores += EvaluateLineMiniMax(4,1,4,2,4,3,4,4); // row 4 -2 
			                        scores += EvaluateLineMiniMax(0,0,1,0,2,0,3,0); // col 0 -1 
			                        scores += EvaluateLineMiniMax(1,0,2,0,3,0,4,0); // col 0 -2 
			                        scores += EvaluateLineMiniMax(0,1,1,1,2,1,3,1); // col 1 -1 
			                        scores += EvaluateLineMiniMax(1,1,2,1,3,1,4,1); // col 1 -2 
			                        scores += EvaluateLineMiniMax(0,2,1,2,2,2,3,2); // col 2 -1 
			                        scores += EvaluateLineMiniMax(1,2,2,2,3,2,4,2); // col 2 -2 
			                        scores += EvaluateLineMiniMax(0,3,1,3,2,3,3,3); // col 3 -1 
			                        scores += EvaluateLineMiniMax(1,3,2,3,3,3,4,3); // col 3 -2 
			                        scores += EvaluateLineMiniMax(0,4,1,4,2,4,3,4); // col 4 -1 
			                        scores += EvaluateLineMiniMax(1,4,2,4,3,4,4,4); // col 4 -2 
			                        scores += EvaluateLineMiniMax(0,0,1,1,2,2,3,3); // left diagonal -1 
			                        scores += EvaluateLineMiniMax(1,1,2,2,3,3,4,4); // left diagonal -2 
			                        scores += EvaluateLineMiniMax(0,4,1,3,2,2,3,1); // right diagonal -1 
			                        scores += EvaluateLineMiniMax(1,3,2,2,3,1,4,0); // right diagonal -2 
			                        scores += EvaluateLineMiniMax(0,1,1,2,2,3,3,4); 
			                        scores += EvaluateLineMiniMax(1,0,2,1,3,2,4,3); 
			                        scores += EvaluateLineMiniMax(0,3,1,2,2,1,3,0); 
			                        scores += EvaluateLineMiniMax(1,4,2,3,3,3,4,1); 
			                         
			                        return scores; 
			                } 
			    
				//6 - a function that returns the score for player/computer 
				private int EvaluateLineMiniMax( 
			                                        int row1, int col1, 
			                                        int row2, int col2, 
			                                        int row3, int col3, 
			                                        int row4, int col4 
			                                        ){ 
			                        int score = 0; 
			                        int empty =0; 
			                        int computer = 0; 
			                        int player = 0; 
			                         
			                        String[] marks = new String [4]; 
			                         
			                        marks[0] = buttons[row1][col1].getText(); 
			                        marks[1] = buttons[row2][col2].getText(); 
			                        marks[2] = buttons[row3][col3].getText(); 
			                        marks[3] = buttons[row4][col4].getText(); 
			                         
			                        for(int i = 0 ; i < marks.length; i++) 
			                        { 
			                                if(marks[i].equals("O")) 
			                                { 
			                                computer++; 
			                                }else if(marks[i].equals("X")) 
			                                { 
			                                player++; 
			                                }else 
			                                { 
			                                empty++; 
			                                 
			                                } 
			                        } 
			                         
			                        // Now Let's calculate the score 
			                        // as I am a computer, the higher the player's winning prob is, the better 
			                        if( empty == 4){ 
			                        score = 1; 
			                        }else if( empty == 3 && ( computer == 1 )){ 
			                        score +=5; 
			                        }else if( empty == 2 && ( computer == 2  )){ 
			                        score +=15; 
			                        }else if( empty == 1 && ( computer == 3  )){ 
			                        score +=25; // increase a way higher score 
			                        }else if( computer == 4 ) 
			                        {score +=65;         
			                        }else if( empty == 3 && ( player == 1 )){ 
			                        score +=-5; 
			                        }else if( empty == 2 && ( player == 2 )){ 
			                        score +=-15; 
			                        }else if( empty == 1 && ( player == 3 )){ 
			                        score +=-25; // increase a way higher score 
			                        } 
			                        else if( computer == 4 ){
			                        score +=-65;         
			                        }else{ 
			                        //score += -10000; 
			                        } 
			                   return score; 
			                } 
			        
				//4 - an int[] array that stores the winning patterns as its elements
				private int[] WinningPatterns = { 
			                         0b1111000000000000000000000, 
			                         0b0111100000000000000000000, 
			                         0b0000011110000000000000000, 
			                         0b0000001111000000000000000, 
			                         0b0000000000111100000000000, 
			                         0b0000000000011110000000000, 
			                         0b0000000000000001111000000, 
			                         0b0000000000000000111100000, 
			                         0b0000000000000000000011110, 
			                         0b0000000000000000000001111, // rows 
			                         0b1000010000100001000000000, 
			                         0b0000010000100001000010000, 
			                         0b0100001000010000100000000, 
			                         0b0000001000010000100001000, 
			                         0b0010000100001000010000000, 
			                         0b0000000100001000010000100, 
			                         0b0001000010000100001000000, 
			                         0b0000000010000100001000010, 
			                         0b0000100001000010000100000, 
			                         0b0000000001000010000100001,// cols 
			                         0b1000001000001000001000000, 
			                         0b0000001000001000001000001, 
			                         0b0000100010001000100000000, 
			                         0b0000000010001000100010000, // diagonals 
			                         0b0100000100000100000100000, // newly added 
			                         0b0000010000010000010000010, 
			                         0b0001000100010001000000000, 
			                         0b0000000001000100010001000 
			                   }; 
			                 
				//3 - a function that returns true/false depending on whether 
				private boolean hasWon(String thePlayer) { 
			                      int pattern = 0b0000000000000000000000000;  // 25-bit pattern for the 4 cells 
			                      for (int row = 0; row < buttons.length; row++) { 
			                         for (int col = 0; col < buttons[0].length; col++) { 
			                            if (buttons[row][col].getText().equals(thePlayer)) { 
			                               pattern |= (1 << (row * buttons[0].length + col)); 
			                            } 
			                         } 
			                      } 
			                      for (int winningPattern : WinningPatterns) { 
			                         if ((pattern & winningPattern) == winningPattern) {
			                        	 return true; 
			                         }
			                      } 
			                   return false; 
			                } 
		
			//Algorithm #4: MiniMaxSearchAB
			public void MiniMaxSearchAB() {
			                try{ 
			                    Thread.sleep(50); 
			                    }catch(InterruptedException e123 ) 
			                    { 
			                    System.out.println(e123.getMessage()); 
			                    } 
			                    int CoX = -1; 
			                    int CoY = -1; 
			                    // MiniMax Logic Start 
			                    int[] result = new int[3]; 
			                    int seed = -1; 
			                    int step = 0;
			                    if(hint && move < 2) 
			                    { 
			                            do { 
			                                    seed = (int) (Math.random()*5); 
			                                    if(seed %2 ==0) 
			                                    { 
			                                            seed= seed+1; 
			                                    } 
			                                    result[1] = guide[seed]; 
			                                    result[2] = guide[seed+1]; 
			                                    }while (buttons[result[1]][result[2]].getText().equals("O") || buttons[result[1]][result[2]].getText().equals("X")); 
			                         //   move++; 
			                    }else{ 
			                    		if(move <4 ) step = 4;
			                    		else if(move < 6) step =5;
			                    		else if(move < 8) step =6;
			                    		else step = 7;
			                         result = MiniMaxAB(5+step, turn, Integer.MIN_VALUE, Integer.MAX_VALUE); 
			                    } 
			                    move++;
			                    CoX = result[1]; // 0 is for the score 
			                    CoY = result[2]; 
			                     // sets the seed on the grid according to the function 
			                     buttons[CoX][CoY].setText(turn); 
			                    
			                     CheckWin(turn,CoX, CoY); 
			                     if(turn.equals("O")) 
			                     {         
			                             turn = "X"; 
			                             // change  to the opponent's turn 
			                     }else{ 
			                             turn = "O"; 
			                             // change  to the opponent's turn 
			                     } 
			    } 

				private int[] MiniMaxAB(int depth, String player, int alpha, int beta) 
			    { 
			            ArrayList<int[]> nextMoves = getMoves(); 
			            
			            int bestScore = (player.equals("O"))? Integer.MIN_VALUE : Integer.MAX_VALUE; 
			            
			              int score; 
			          int bestRow = -1; 
			          int bestCol = -1; 
			      
			          if (nextMoves.isEmpty() || depth == 0) { 
			             // Gameover or depth reached, evaluate score 
			                  score = evaluate(); 
			             return new int[] {score, bestRow, bestCol}; 
			          } else { 
			             for (int[] move : nextMoves) { 
			                // Try this move for the current "player" 
			                buttons[move[0]][move[1]].setText(player); 
			                if (player.equals("O")) {  // "O" (computer) is maximizing player 
			                        score = MiniMaxAB(depth - 1, "X", alpha, beta)[0]; 
			                   if (score > alpha) { 
			                      alpha = score; 
			                      bestRow = move[0]; 
			                      bestCol = move[1]; 
			                   } 
			                } else {  // "X" is minimizing player 
			                        score = MiniMaxAB(depth - 1, "O", alpha, beta)[0]; 
			                   if (score < beta) { 
			                      beta = score; 
			                      bestRow = move[0]; 
			                      bestCol = move[1]; 
			                   } 
			                } 
			                // Undo move 
			                buttons[move[0]][move[1]].setText(" "); 
			                
			                if(alpha >= beta) break; 
			             } 
			          } 
			          System.out.println(depth+"|"+player+"|"+bestScore+"|"+bestRow+"|"+ bestCol); 
			          //System.out.println("depth: "+ depth+" player "+player +" "+bestScore+" "+bestRow+" "+bestCol); 
			          return new int[] { (player.equals("O") ? alpha: beta), bestRow, bestCol}; 
			
						}
						
			public void CheckWin(String seed, int r, int c) {
				
							boolean result = true;
							
							for (int row = 0; row <5; row ++) {
								for (int col = 0; col < 5; col++) {
									if(buttons[row][col].getText().equals(" ")) {
										
										result = false;
										  // the game will not end until all the positions within the gameboard are filled.
									}
								}
							}	
							
							if (result == true) {
							message.setText("game end.");	
							//System.out.println("Upper");
							gameover = true;
							// if there is no empty space within the gameboard, true will be assigned to gameover.
							}
			
			
							if (
									
									   buttons[r][0].getText().equals(seed)
									&& buttons[r][1].getText().equals(seed)				
									&& buttons[r][2].getText().equals(seed)
									&& buttons[r][3].getText().equals(seed)
			
									|| buttons[r][1].getText().equals(seed)
									&& buttons[r][2].getText().equals(seed)				
									&& buttons[r][3].getText().equals(seed)
									&& buttons[r][4].getText().equals(seed)
								//horizontals
									
									|| buttons[0][c].getText().equals(seed)
									&& buttons[1][c].getText().equals(seed)
									&& buttons[2][c].getText().equals(seed)
									&& buttons[3][c].getText().equals(seed)
									
									|| buttons[1][c].getText().equals(seed)
									&& buttons[2][c].getText().equals(seed)
									&& buttons[3][c].getText().equals(seed)
									&& buttons[4][c].getText().equals(seed)
								// verticals
									
									|| buttons[0][0].getText().equals(seed)
									&& buttons[1][1].getText().equals(seed)
									&& buttons[2][2].getText().equals(seed)
									&& buttons[3][3].getText().equals(seed)
			
									|| buttons[1][1].getText().equals(seed)
									&& buttons[2][2].getText().equals(seed)
									&& buttons[3][3].getText().equals(seed)
									&& buttons[4][4].getText().equals(seed)
								//left-right diagonal
									
									|| buttons[4][0].getText().equals(seed)
									&& buttons[3][1].getText().equals(seed)
									&& buttons[2][2].getText().equals(seed)
									&& buttons[1][3].getText().equals(seed)
			
									|| buttons[3][1].getText().equals(seed)
									&& buttons[2][2].getText().equals(seed)
									&& buttons[1][3].getText().equals(seed)
									&& buttons[0][4].getText().equals(seed)
								//right-left diagonal
							
									|| buttons[0][1].getText().equals(seed)
									&& buttons[1][2].getText().equals(seed)
									&& buttons[2][3].getText().equals(seed)
									&& buttons[3][4].getText().equals(seed)
									
									|| buttons[1][0].getText().equals(seed)
									&& buttons[2][1].getText().equals(seed)
									&& buttons[3][2].getText().equals(seed)
									&& buttons[4][3].getText().equals(seed)
								//4 left-right diagonal
									
									|| buttons[4][1].getText().equals(seed)
									&& buttons[3][2].getText().equals(seed)
									&& buttons[2][3].getText().equals(seed)
									&& buttons[1][4].getText().equals(seed)
									 
									||buttons[3][0].getText().equals(seed)
									&&buttons[2][1].getText().equals(seed)
									&&buttons[1][2].getText().equals(seed)
									&&buttons[0][3].getText().equals(seed)
								//4 right-left diagonal
									
								// possible combinations of coordinates that form different lines
								// (horizontal line (in the perspective of the seed), vertical line (in the perspective of the seed)
								// , left-right diagonal, and right-left diagonal that indicates the winning of the seed
								// , if the indexes within the line are all filled with the seed.  
								){
								
								int numWinner = 0;
								for (int i = 0; i < 5; i++) {
									for (int j = 0; j < 5; j++) {
										if(buttons[i][j].getText().equals(seed)) {
											numWinner++;
									}
								}
							}
								message.setText(seed + " Wins, " + Integer.toString(numWinner));
								// display a message that shows the seed that won the game and the number of moves it took to win.

								Winner = seed;
								
								gameover = true;
								// if one wins, assign true to gameover. 
				
							}
						}
						
			public static void main (String [] args) {
						SwingUtilities.invokeLater(new Runnable() {
							public void run(){
								new TicTacToeNEWGUI2();
								}
							}
						);
						
						JFrame f = new JFrame();
						f.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
			
						}
					}