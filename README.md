# 🏁 Checkers AI Game

An intelligent **Checkers game** implemented in Python using Pygame with an AI opponent powered by the **Minimax algorithm**. Play against a smart computer that makes strategic moves to challenge your gameplay.

## 🎮 **Features**

### **Game Mechanics**
- **Classic 8x8 checkers board** with traditional rules
- **Human vs AI gameplay** - You play as Red, AI plays as White
- **Interactive mouse controls** - Click to select and move pieces
- **King pieces** with enhanced movement abilities
- **Visual crown indicator** for promoted pieces

### **AI Intelligence** 
- **Minimax algorithm** with configurable search depth
- **Strategic decision making** - AI evaluates multiple moves ahead  
- **Optimized game tree search** for challenging gameplay
- **Real-time move calculation** during your turn

### **Visual Design**
- **Pygame-based GUI** with smooth graphics
- **Color-coded pieces** (Red for human, White for AI)
- **Grid-based board layout** with clear piece positioning
- **Real-time game state updates**

## 🚀 **Getting Started**

### **Prerequisites**
- **Python 3.7+**
- **pip** (Python package manager)

### **Installation**

1. **Clone the repository:**
   ```bash
   git clone https://github.com/AlejandraSof/CheckersAI.git
   cd CheckersAI
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the game:**
   ```bash
   python main.py
   ```

## 🎯 **How to Play**

### **Game Rules**
1. **Red pieces** (human player) move first
2. **Click a piece** to select it
3. **Click a valid square** to move the selected piece
4. **Diagonal moves only** - pieces move diagonally forward
5. **Jump opponents** to capture their pieces
6. **Reach the opposite end** to promote pieces to Kings
7. **Win by capturing** all opponent pieces or blocking their moves

### **Controls**
- **Mouse Click**: Select pieces and make moves
- **Window Close**: Exit the game

### **AI Behavior**
- AI automatically makes its move after you complete yours
- **White pieces** are controlled by the AI
- AI uses **depth-2 search** by default (configurable in code)
- Game ends when either player has no valid moves

## 🏗️ **Project Structure**

```
CheckersAI/
├── main.py                 # Main game loop and event handling
├── requirements.txt        # Python dependencies
├── assets/
│   └── crown.png          # King piece crown graphic
├── checkers/
│   ├── __init__.py
│   ├── board.py           # Board representation and logic
│   ├── constants.py       # Game constants (colors, dimensions)
│   ├── game.py           # Game state management
│   └── piece.py          # Individual piece logic
└── minimax/
    ├── __init__.py
    └── algorithm.py       # Minimax AI implementation
```

## 🧠 **AI Algorithm Details**

### **Minimax Implementation**
- **Recursive tree search** evaluating possible game states
- **Alpha-beta pruning** for optimization (can be extended)
- **Position evaluation** based on piece count and positioning
- **Configurable search depth** for difficulty adjustment

### **Evaluation Function**
The AI evaluates board positions based on:
- **Material advantage**: Number of pieces vs opponent
- **King pieces**: Higher value than regular pieces
- **Board positioning**: Strategic piece placement

### **Search Strategy**
- **Depth-limited search** prevents infinite computation
- **Alternating maximizing/minimizing** players
- **Best move selection** from evaluated possibilities

## ⚙️ **Configuration**

### **Adjusting AI Difficulty**
In `main.py`, modify the depth parameter:
```python
depth = 2  # Increase for harder AI, decrease for easier
```

### **Game Settings**
In `checkers/constants.py`:
- **Board dimensions**: `WIDTH`, `HEIGHT`, `ROWS`, `COLS`
- **Colors**: `RED`, `WHITE`, `BLACK`, `BLUE`, `GREY`
- **Piece size**: `SQUARE_SIZE`

## 🎯 **Learning Objectives**

This project demonstrates:

### **Algorithm Implementation**
- **Minimax algorithm** for game tree search
- **Recursive problem solving** strategies
- **Game state evaluation** techniques

### **Software Engineering**
- **Modular code organization** with clear separation of concerns
- **Object-oriented design** with classes for game components
- **Event-driven programming** with Pygame

### **Game Development**
- **2D graphics rendering** and animation
- **User interface design** for interactive gameplay  
- **Game loop architecture** with state management

## 🛠️ **Future Enhancements**

### **Algorithm Improvements**
- **Alpha-beta pruning** for faster search
- **Iterative deepening** for better time management
- **Advanced evaluation functions** considering piece positioning
- **Opening book** for strategic early game play

### **Gameplay Features**
- **Multiple difficulty levels** 
- **Human vs Human mode**
- **Game replay and analysis**
- **Save/load game states**
- **Move history tracking**

### **UI/UX Improvements**
- **Sound effects** for moves and captures
- **Animated piece movements**
- **Menu system** with options
- **Better visual feedback** for valid moves

## 🔧 **Technical Requirements**

- **Python**: 3.7 or higher
- **Pygame**: 2.1.0 or higher  
- **NumPy**: 1.21.0 or higher (for potential extensions)
- **Operating System**: Windows, macOS, or Linux

## 🤝 **Contributing**

Feel free to fork this project and submit pull requests for:
- Bug fixes and optimizations
- New features and game modes
- UI/UX improvements
- Algorithm enhancements

## 📚 **Educational Value**

This project serves as an excellent learning resource for:
- **Artificial Intelligence**: Minimax algorithm implementation
- **Game Development**: Pygame framework usage
- **Python Programming**: Object-oriented design patterns
- **Computer Science**: Tree search algorithms and evaluation functions

---

*This Checkers AI project showcases the intersection of classic game development and artificial intelligence, providing both entertainment and educational value.*