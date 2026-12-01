# OOP2026
### Homework1
```Java
public class Homework1{
  public static void main(String []args){
    int i, j;
    for(i=0; i<10; i++) {
      for(j=0; j<10; j++) {
        System.out.print("#");
      }
      System.out.println("");
    }
  }
}
```
![Alt homework5](./images/2026-09-21-143847.png)

### Homework2
```Java
public class Homework1{
  public static void main(String []args){
    int i, j;
    for(i=0; i<10; i++) {
      for(j=0; j<10; j++) {
        System.out.print("#");
      }
      System.out.println(""); ggg
    }
  }
}
```
![Alt homework5](./images/2026-09-21-143847.png)


### Homework３
```Java
public class HelloWorld {
    public static void main(String[] args) {
    	
    	long prev = 1;
        long curr = 1;
        
        for(int i = 2; i <= 20; i++) {
            long next = prev + curr;
            double ratio = (double) next / curr;
            System.out.printf("%d/%d=%.3f  ", next, curr, ratio);
            if((i - 1) % 4 == 0) {
                System.out.println();
            }
            prev = curr;
            curr = next;
        }
        System.out.println("\n");
    }
}
```

<img width="656" height="196" alt="image" src="https://github.com/user-attachments/assets/18a09a0a-6e93-406d-8921-429c9945e91b" />


### Homework4
```Java
public class HelloWorld {
    public static void main(String[] args) {
    	for(int j = 1; j <= 9; j++) {
            for(int i = 1; i <= 9; i++) {
                System.out.print(i + "*" + j + "=" + (i * j) + "\t");
            }
            System.out.println();
        }
    }
}

```
<img width="640" height="246" alt="image" src="https://github.com/user-attachments/assets/80613800-b88c-4141-be89-750923e3d7a4" />




### Homework5
```Java
public class HelloWorld {
    public static void main(String[] args) {
      
        int i;
     double j=0;
        int h=0;
  
        double a=0;
      
        for(i=1; i<1000;i++) {
        
        	if(i%2==1){
                
                j=4.0/(h*2+1);
                h++;
               a+=j;
               
                    
            }
            
        	if(i%2==0){
                
              j=4.0/(h*2+1);
                h++;
              a-=j;
                
                    
            }
            
        }
        
            System.out.printf("%.4f",a);
            
             
        	
    }
}
```
<img width="552" height="257" alt="image" src="https://github.com/user-attachments/assets/1f46af6d-4efe-4731-ab77-add1f4343513" />

### Homework5-2
```Java
public class HelloWorld {
    public static void main(String[] args) {
      
        int i;
     double j=0;
        int h=0;
        double k=0;
        double a=0;
      
        for(i=0; i<1000;i++) {
        
        	if(i%2==0){
             k = Math.pow(3, i); 
                j=(1.0* Math.sqrt(12))/(k*(h*2+1));
                h++;
               a+=j;
               
                    
            }
            
        	if(i%2==1){
                 k = Math.pow(3, i); 
              j=(1.0* Math.sqrt(12))/(k*(h*2+1));
                h++;
              a-=j;
                
                    
            }
            
        }
        
            System.out.printf("%.4f",a);
            
             
        	
    }
}


```

<img width="225" height="174" alt="image" src="https://github.com/user-attachments/assets/557aca71-1492-4f3c-8a6d-9a118fc4c3ef" />

### Homework6
```Java
var n = 10;
var binomial = [];

for (var i = 0; i < n; i++) {
    binomial[i] = [];
    for (var j = 0; j <= i; j++) {
        if (j === 0 || j === i) {
            binomial[i][j] = 1;
        } else {
            binomial[i][j] = binomial[i - 1][j - 1] + binomial[i - 1][j];
        }
    }
}

var result = "";
for (var i = 0; i < n; i++) {
    for (var j = 0; j <= i; j++) {
        result += binomial[i][j] + " ";
    }
    result += "<br>";
}

```
<img width="308" height="221" alt="image" src="https://github.com/user-attachments/assets/a90f233d-8598-4de5-9cce-06e5bf5e2b64" />

### Homework７
```Java
public class Helloworld {
    public static void main(String[] args) {

        int[] data = new int[20];

       
        for (int i = 0; i < 20; i++) {
            data[i] = (int)(Math.random() * 100);
        }

      
        for (int a = 0; a < data.length - 1; a++) {

            
            int min = a;

          
            for (int b = a + 1; b < data.length; b++) {
                if (data[b] < data[min]) {
                    min = b;
                }
            }

          
            int temp = data[a];
            data[a] = data[min];
            data[min] = temp;
        }

    
        for (int i = 0; i < data.length; i++) {
            System.out.println(data[i]);
        }
    }
}
```

<img width="194" height="516" alt="image" src="https://github.com/user-attachments/assets/ad94afe6-ed12-4f98-8b62-887ee32c7f4a" />

### Homework８
```Java
public class helloworld {
    public static void main(String[] args) {

        int score[][] = new int[30][5];

       
        for (int i = 0; i < 30; i++) {
            for (int j = 0; j < 4; j++) {
                score[i][j] = (int)(Math.random() * 101);
            }
        }

     
        for (int i = 0; i < 30; i++) {
            score[i][4] = score[i][0]
                        + score[i][1]
                        + score[i][2]
                        + score[i][3];
        }

     
        System.out.println("번호\t국어\t영어\t수학\t과학\t총점");

        for (int i = 0; i < 30; i++) {
            System.out.printf("%d\t%d\t%d\t%d\t%d\t%d%n",
                    i + 1,
                    score[i][0],
                    score[i][1],
                    score[i][2],
                    score[i][3],
                    score[i][4]);
        }
    }
}
```
<img width="236" height="668" alt="image" src="https://github.com/user-attachments/assets/f83da7f4-ba07-41e4-9777-f9ef6a8a33c6" />

### Homework１０
```Java
public class Helloworld {
    public static void main(String[] args) {
        int arrayCount = 1000;
        int maxValue = 100;
        int binSize = 10;
        int displayScale = 5;
        if (args.length >= 4) {
            arrayCount = Integer.parseInt(args[0]);
            maxValue = Integer.parseInt(args[1]);
            binSize = Integer.parseInt(args[2]);
            displayScale = Integer.parseInt(args[3]);
        }

        int[] data = new int[arrayCount];

        for (int i = 0; i < arrayCount; i++) {
            data[i] = (int) (Math.random() * maxValue);
        }

        int binCount = (maxValue + binSize - 1) / binSize;
        int[] histogram = new int[binCount];

        for (int i = 0; i < arrayCount; i++) {
            int bin = data[i] / binSize;
            histogram[bin]++;
        }

        for (int i = 0; i < binCount; i++) {
            int start = i * binSize;
            int end = Math.min(start + binSize - 1, maxValue - 1);

            System.out.printf("%2d~%-2d\t", start, end);

            int count = histogram[i] / displayScale;

            for (int j = 0; j < count; j++) {
                System.out.print("#");
            }

            System.out.println();
        }
    }
}
```
<img width="346" height="336" alt="image" src="https://github.com/user-attachments/assets/6996a769-8bec-4007-95c5-9009b6e9f8e8" />

### Homework１１
```Java
public class Calculator {
public static void main(String[] args) {    
		int array_count;
		if(args.length !=1)
			return;
		array_count = Integer.parseInt(args[0]);
		int[] arr = new int[array_count];
		for (int i=0; i<array_count; i++) {
			arr[i] = (int) (Math.random()*100);
		}
		for (int i=0; i<array_count; i++) {
			System.out.print(arr[i] + " ");  
		}
		System.out.println();
		double sum = 0;
		for (int i=0; i<array_count; i++) {
			sum+=arr[i];
		}
		System.out.printf("arithematic mean : = %f\n", sum/array_count);
		double prod = 1;
		for (int i=0; i<array_count; i++) {
			prod*=arr[i];
		}
		System.out.printf("geometric mean : = %f\n", Math.pow(prod, 1.0/array_count));
    double six =1;
    for (int i=0; i<array_count; i++){
        six+=1.0/arr[i];
        
    }  System.out.printf("hamonoic mean : = %f\n", array_count/six );
    int[] sortedArr = arr.clone();
        java.util.Arrays.sort(sortedArr);
        double median;
        if (array_count % 2 == 0) {
            median = (sortedArr[array_count / 2 - 1] + sortedArr[array_count / 2]) / 2.0;
        } else {
            median = sortedArr[array_count / 2];
        }
        System.out.printf("median           : = %f\n", median);
		
	}
}
```
<img width="835" height="206" alt="image" src="https://github.com/user-attachments/assets/420060e4-a998-44c6-8838-0824b8254f9a" />

### Homework１３
```Java
import java.util.Scanner;

public class miniCalculator {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        
        while (true) {
            String inputString = scanner.nextLine();
            
            // Program exit condition
            if (inputString.equalsIgnoreCase("exit")) {
                break;
            }
            
            System.out.println(inputString);
            String[] arr = inputString.split(" ");
            int result = 0;
            
            // Case 1: 2 operands and 1 operator (e.g., 2 + 3)
            if (arr.length == 3) {
                result = calculate(Integer.parseInt(arr[0]), arr[1], Integer.parseInt(arr[2]));
            } 
            // Case 2: 3 operands and 2 operators (e.g., 2 + 4 # 7)
            else if (arr.length == 5) {
                int num1 = Integer.parseInt(arr[0]);
                String op1 = arr[1];
                int num2 = Integer.parseInt(arr[2]);
                String op2 = arr[3];
                int num3 = Integer.parseInt(arr[4]);
                
                // Operator Precedence: if op2 is (# or /) and op1 is (+ or -), calculate op2 first!
                if ((op2.equals("#") || op2.equals("/")) && (op1.equals("+") || op1.equals("-"))) {
                    int temp = calculate(num2, op2, num3);
                    result = calculate(num1, op1, temp);
                } else {
                    // Otherwise, calculate from left to right
                    int temp = calculate(num1, op1, num2);
                    result = calculate(temp, op2, num3);
                }
            }
            
            System.out.println(result);
        }
        scanner.close();
    }

    // Helper method to perform arithmetic operations
    private static int calculate(int a, String op, int b) {
        if (op.equals("+")) return a + b;
        if (op.equals("-")) return a - b;
        if (op.equals("#")) return a * b; // '#' acts as multiplication
        if (op.equals("/")) return a / b; // '/' acts as division
        return 0;
    }
}
<img width="754" height="436" alt="image" src="https://github.com/user-attachments/assets/c7712908-d0e6-4b9e-8143-2ce3b1dc680b" />

```

### Homework１4
```Java
import java.util.Arrays;

class Numbers {
    int num[];
    Numbers(int num[]) { this.num = num; }

    double getArithmaticMean() { 
        return Arrays.stream(num).average().orElse(0); 
    }
    double getHarmonicMean() { 
        return num.length / Arrays.stream(num).mapToDouble(x -> 1.0 / x).sum(); 
    }
    double getGeometricMean() { 
        return Math.exp(Arrays.stream(num).mapToDouble(Math::log).sum() / num.length); 
    }
    int getMedian() { 
        Arrays.sort(num); 
        return num[num.length / 2]; 
    }

    void drawHistogram(int start, int end, int binCount, int scale) {
        int binSize = (end - start) / binCount;
        int[] bins = new int[binCount];
        for (int n : num) if (n >= start && n < end) bins[(n - start) / binSize]++;

        for (int i = 0; i < binCount; i++) {
            System.out.printf("%3d ~ %3d : ", start + i * binSize, start + (i + 1) * binSize);
            for (int j = 0; j < bins[i] / scale; j++) System.out.print("*");
            System.out.println(" (" + bins[i] + ")");
        }
    }
}

public class NumbersTest {
    public static void main(String[] args) {
        int data[] = new int[100];
        for (int i = 0; i < 100; i++) data[i] = (int) (Math.random() * 100) + 1;

        Numbers obj = new Numbers(data);
        System.out.printf("Arithmetic Mean : %5.2f\n", obj.getArithmaticMean());
        System.out.printf("Geometric Mean  : %5.2f\n", obj.getGeometricMean());
        System.out.printf("Harmonic Mean   : %5.2f\n", obj.getHarmonicMean());
        System.out.printf("Median Value    : %d\n", obj.getMedian());
        obj.drawHistogram(0, 100, 10, 1);
    }
}
<img width="789" height="362" alt="image" src="https://github.com/user-attachments/assets/5776c223-e6f2-4073-b4d9-ae5a97ddff25" />


  ### GUI 2048
'''
package game2048;

import java.awt.*;
import java.awt.event.*;
import java.util.ArrayList;
import java.util.List;
import java.util.Random;
import java.util.prefs.Preferences;
import javax.swing.*;

/**
 * 2048 게임 (Swing GUI)
 * 조작: 방향키 또는 WASD 로 이동, R 새 게임, Z 한 번 되돌리기
 */
public class Game2048 extends JPanel {

    private static final int SIZE = 4;
    private static final int TILE = 100;
    private static final int GAP = 12;
    private static final int TOP = 110;           // 위쪽 점수판 높이
    private static final int BOARD = SIZE * TILE + (SIZE + 1) * GAP;

    private static final Color BG = new Color(0x1E2230);
    private static final Color BOARD_BG = new Color(0x2B3042);
    private static final Color EMPTY = new Color(0x363C52);
    private static final Color TEXT = new Color(0xECEFF7);
    private static final Color MUTED = new Color(0x9AA3BD);

    private int[][] grid = new int[SIZE][SIZE];
    private int[][] prevGrid;
    private int score, prevScore, best;
    private boolean won, keepGoing, over;
    private final Random rnd = new Random();
    private final Preferences prefs = Preferences.userNodeForPackage(Game2048.class);

    // 새로 생긴 타일 / 합쳐진 타일 표시용 (짧은 확대 효과)
    private final boolean[][] fresh = new boolean[SIZE][SIZE];
    private final boolean[][] merged = new boolean[SIZE][SIZE];
    private float pop = 1f;
    private final Timer popTimer;

    public Game2048() {
        setPreferredSize(new Dimension(BOARD + 40, BOARD + TOP + 40));
        setBackground(BG);
        setFocusable(true);
        best = prefs.getInt("best", 0);

        popTimer = new Timer(15, e -> {
            pop = Math.min(1f, pop + 0.12f);
            if (pop >= 1f) ((Timer) e.getSource()).stop();
            repaint();
        });

        addKeyListener(new KeyAdapter() {
            @Override
            public void keyPressed(KeyEvent e) {
                switch (e.getKeyCode()) {
                    case KeyEvent.VK_LEFT, KeyEvent.VK_A -> move(0);
                    case KeyEvent.VK_UP, KeyEvent.VK_W -> move(1);
                    case KeyEvent.VK_RIGHT, KeyEvent.VK_D -> move(2);
                    case KeyEvent.VK_DOWN, KeyEvent.VK_S -> move(3);
                    case KeyEvent.VK_R -> newGame();
                    case KeyEvent.VK_Z -> undo();
                    case KeyEvent.VK_ENTER -> { if (won && !keepGoing) { keepGoing = true; repaint(); } }
                    default -> { }
                }
            }
        });

        addMouseListener(new MouseAdapter() {
            @Override
            public void mousePressed(MouseEvent e) {
                requestFocusInWindow();
                if (newGameButton().contains(e.getPoint())) newGame();
            }
        });

        newGame();
    }

    private Rectangle newGameButton() {
        return new Rectangle(20 + BOARD - 130, 62, 130, 36);
    }

    private void newGame() {
        grid = new int[SIZE][SIZE];
        prevGrid = null;
        score = 0;
        won = keepGoing = over = false;
        clearMarks();
        addRandom();
        addRandom();
        startPop();
    }

    private void undo() {
        if (prevGrid == null) return;
        grid = prevGrid;
        score = prevScore;
        prevGrid = null;
        over = false;
        clearMarks();
        repaint();
    }

    private void clearMarks() {
        for (int r = 0; r < SIZE; r++)
            for (int c = 0; c < SIZE; c++) { fresh[r][c] = false; merged[r][c] = false; }
    }

    private void addRandom() {
        List<int[]> empty = new ArrayList<>();
        for (int r = 0; r < SIZE; r++)
            for (int c = 0; c < SIZE; c++)
                if (grid[r][c] == 0) empty.add(new int[]{r, c});
        if (empty.isEmpty()) return;
        int[] p = empty.get(rnd.nextInt(empty.size()));
        grid[p[0]][p[1]] = rnd.nextInt(10) == 0 ? 4 : 2;
        fresh[p[0]][p[1]] = true;
    }

    /** dir: 0=왼쪽, 1=위, 2=오른쪽, 3=아래. 판을 돌려서 항상 '왼쪽으로 밀기'로 처리 */
    private void move(int dir) {
        if (over || (won && !keepGoing)) return;

        int[][] before = copy(grid);
        int beforeScore = score;
        clearMarks();

        int[][] g = rotate(grid, dir);
        boolean[][] m = new boolean[SIZE][SIZE];
        boolean moved = false;

        for (int r = 0; r < SIZE; r++) {
            int[] line = new int[SIZE];
            int n = 0;
            for (int c = 0; c < SIZE; c++) if (g[r][c] != 0) line[n++] = g[r][c];

            int[] out = new int[SIZE];
            int k = 0;
            for (int i = 0; i < n; i++) {
                if (i + 1 < n && line[i] == line[i + 1]) {
                    out[k] = line[i] * 2;
                    score += out[k];
                    m[r][k] = true;
                    if (out[k] == 2048) won = true;
                    i++;
                } else {
                    out[k] = line[i];
                }
                k++;
            }
            for (int c = 0; c < SIZE; c++) {
                if (g[r][c] != out[c]) moved = true;
                g[r][c] = out[c];
            }
        }

        if (!moved) return;

        grid = rotateBack(g, dir);
        boolean[][] mb = rotateBackBool(m, dir);
        for (int r = 0; r < SIZE; r++) System.arraycopy(mb[r], 0, merged[r], 0, SIZE);

        prevGrid = before;
        prevScore = beforeScore;
        addRandom();

        if (score > best) { best = score; prefs.putInt("best", best); }
        if (!canMove()) over = true;
        startPop();
    }

    private boolean canMove() {
        for (int r = 0; r < SIZE; r++)
            for (int c = 0; c < SIZE; c++) {
                if (grid[r][c] == 0) return true;
                if (c + 1 < SIZE && grid[r][c] == grid[r][c + 1]) return true;
                if (r + 1 < SIZE && grid[r][c] == grid[r + 1][c]) return true;
            }
        return false;
    }

    private void startPop() {
        pop = 0.5f;
        popTimer.restart();
        repaint();
    }

    // ---------- 판 돌리기 (시계 반대 방향으로 dir 번) ----------
    private static int[][] copy(int[][] a) {
        int[][] b = new int[SIZE][];
        for (int i = 0; i < SIZE; i++) b[i] = a[i].clone();
        return b;
    }

    private static int[][] rotCCW(int[][] a) {
        int[][] b = new int[SIZE][SIZE];
        for (int r = 0; r < SIZE; r++)
            for (int c = 0; c < SIZE; c++)
                b[SIZE - 1 - c][r] = a[r][c];
        return b;
    }

    private static int[][] rotCW(int[][] a) {
        int[][] b = new int[SIZE][SIZE];
        for (int r = 0; r < SIZE; r++)
            for (int c = 0; c < SIZE; c++)
                b[c][SIZE - 1 - r] = a[r][c];
        return b;
    }

    private static int[][] rotate(int[][] a, int dir) {
        int[][] b = copy(a);
        for (int i = 0; i < dir; i++) b = rotCCW(b);
        return b;
    }

    private static int[][] rotateBack(int[][] a, int dir) {
        int[][] b = copy(a);
        for (int i = 0; i < dir; i++) b = rotCW(b);
        return b;
    }

    private static boolean[][] rotateBackBool(boolean[][] a, int dir) {
        int[][] t = new int[SIZE][SIZE];
        for (int r = 0; r < SIZE; r++)
            for (int c = 0; c < SIZE; c++) t[r][c] = a[r][c] ? 1 : 0;
        t = rotateBack(t, dir);
        boolean[][] b = new boolean[SIZE][SIZE];
        for (int r = 0; r < SIZE; r++)
            for (int c = 0; c < SIZE; c++) b[r][c] = t[r][c] == 1;
        return b;
    }

    // ---------- 그리기 ----------
    private static Color tileColor(int v) {
        return switch (v) {
            case 2 -> new Color(0x4A5578);
            case 4 -> new Color(0x51658F);
            case 8 -> new Color(0x2F8F9D);
            case 16 -> new Color(0x2BA88B);
            case 32 -> new Color(0x6DB34F);
            case 64 -> new Color(0xC2A23A);
            case 128 -> new Color(0xE08A3C);
            case 256 -> new Color(0xE36A4A);
            case 512 -> new Color(0xD94C6A);
            case 1024 -> new Color(0xB04DC9);
            case 2048 -> new Color(0x7B5CFF);
            default -> new Color(0x111111);
        };
    }

    @Override
    protected void paintComponent(Graphics g0) {
        super.paintComponent(g0);
        Graphics2D g = (Graphics2D) g0;
        g.setRenderingHint(RenderingHints.KEY_ANTIALIASING, RenderingHints.VALUE_ANTIALIAS_ON);
        g.setRenderingHint(RenderingHints.KEY_TEXT_ANTIALIASING, RenderingHints.VALUE_TEXT_ANTIALIAS_ON);

        int ox = 20, oy = TOP;

        // 제목과 점수
        g.setColor(TEXT);
        g.setFont(new Font("SansSerif", Font.BOLD, 44));
        g.drawString("2048", ox, 60);
        drawScoreBox(g, ox + BOARD - 230, 12, "점수", score);
        drawScoreBox(g, ox + BOARD - 110, 12, "최고", best);

        g.setFont(new Font("SansSerif", Font.PLAIN, 13));
        g.setColor(MUTED);
        g.drawString("방향키/WASD 이동 · Z 되돌리기 · R 새 게임", ox, 88);

        Rectangle b = newGameButton();
        g.setColor(new Color(0x7B5CFF));
        g.fillRoundRect(b.x, b.y, b.width, b.height, 10, 10);
        g.setColor(Color.WHITE);
        g.setFont(new Font("SansSerif", Font.BOLD, 15));
        drawCentered(g, "새 게임", b.x + b.width / 2, b.y + b.height / 2);

        // 판
        g.setColor(BOARD_BG);
        g.fillRoundRect(ox, oy, BOARD, BOARD, 16, 16);

        for (int r = 0; r < SIZE; r++) {
            for (int c = 0; c < SIZE; c++) {
                int x = ox + GAP + c * (TILE + GAP);
                int y = oy + GAP + r * (TILE + GAP);
                int v = grid[r][c];
                if (v == 0) {
                    g.setColor(EMPTY);
                    g.fillRoundRect(x, y, TILE, TILE, 10, 10);
                    continue;
                }
                float s = 1f;
                if (fresh[r][c]) s = pop;
                else if (merged[r][c]) s = 1f + 0.12f * (float) Math.sin(Math.PI * pop);
                int w = Math.round(TILE * s);
                int dx = x + (TILE - w) / 2, dy = y + (TILE - w) / 2;
                g.setColor(tileColor(v));
                g.fillRoundRect(dx, dy, w, w, 10, 10);

                g.setColor(Color.WHITE);
                int fs = v < 100 ? 44 : v < 1000 ? 38 : v < 10000 ? 30 : 24;
                g.setFont(new Font("SansSerif", Font.BOLD, Math.max(10, Math.round(fs * s))));
                drawCentered(g, String.valueOf(v), x + TILE / 2, y + TILE / 2);
            }
        }

        if (over) overlay(g, ox, oy, "게임 오버", "R: 새 게임   Z: 되돌리기");
        else if (won && !keepGoing) overlay(g, ox, oy, "2048 달성!", "Enter: 계속하기   R: 새 게임");
    }

   ### GUI 2048
   
   
  
    private void drawScoreBox(Graphics2D g, int x, int y, String label, int value) {
        g.setColor(BOARD_BG);
        g.fillRoundRect(x, y, 100, 44, 10, 10);
        g.setColor(MUTED);
        g.setFont(new Font("SansSerif", Font.BOLD, 11));
        drawCentered(g, label, x + 50, y + 13);
        g.setColor(TEXT);
        g.setFont(new Font("SansSerif", Font.BOLD, 18));
        drawCentered(g, String.valueOf(value), x + 50, y + 31);
    }

    private void overlay(Graphics2D g, int ox, int oy, String title, String sub) {
        g.setColor(new Color(20, 22, 32, 200));
        g.fillRoundRect(ox, oy, BOARD, BOARD, 16, 16);
        g.setColor(TEXT);
        g.setFont(new Font("SansSerif", Font.BOLD, 40));
        drawCentered(g, title, ox + BOARD / 2, oy + BOARD / 2 - 16);
        g.setColor(MUTED);
        g.setFont(new Font("SansSerif", Font.PLAIN, 15));
        drawCentered(g, sub, ox + BOARD / 2, oy + BOARD / 2 + 28);
    }

    private static void drawCentered(Graphics2D g, String s, int cx, int cy) {
        FontMetrics fm = g.getFontMetrics();
        int x = cx - fm.stringWidth(s) / 2;
        int y = cy - (fm.getAscent() + fm.getDescent()) / 2 + fm.getAscent();
        g.drawString(s, x, y);
    }

    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> {
            JFrame f = new JFrame("2048");
            Game2048 game = new Game2048();
            f.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
            f.setContentPane(game);
            f.pack();
            f.setResizable(false);
            f.setLocationRelativeTo(null);
            f.setVisible(true);
            game.requestFocusInWindow();
        });
    }
}
```



<img width="616" height="832" alt="image" src="https://github.com/user-attachments/assets/a7943a09-8187-4e8c-ab85-1acdbce820ff" />



