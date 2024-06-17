Класс Piece является базовым классом для всех фигур. В нем определены методы инициализации, получения возможных ходов (должен быть переопределен в наследниках), передвижения и клонирования фигуры.

В классах фигур с соответствующими названиями Pawn, King, Knight... определены возможные ходы фигур.

В классе Pawn функция on_move(self, board) отвечает за превращение пешки при её достижении края доски, требует доработки, потому что на данный момент единственная фигура для превращения - ферзь, так ещё и без возможности выбора.

Функция get_hash(board) создает строковое представление доски, объединяя значения всех её клеток, и возвращает хеш этой строки. Это используется для уникальной идентификации состояния доски.

Функция is_check_by_pos(pos, board, color) проверяет, находится ли король под шахом. Проходит по всем фигурам противника и проверяет, может ли любая из них атаковать заданную позицию короля.

Функция find_king_for_board(color, board) ищет короля заданного цвета на доске и возвращает его координаты. Если король не найден, возвращает (-1, -1).

Функция get_available_moves_for_board(board, color) находит все возможные ходы для всех фигур заданного цвета, проверяя каждый ход на наличие шаха для короля. Возвращает список допустимых ходов.

Функция clone_board(board) создает и возвращает копию текущего состояния доски.

The Piece class is the base class for all shapes. It defines the methods of initialization, obtaining possible moves (to be redefined in the heirs), movement and cloning of the figure.

In the classes of figures with the corresponding names Pawn, King, Knight... the possible moves of the pieces are determined.

In the Pawn class, the on_move(self, board) function is responsible for turning a pawn when it reaches the edge of the board, it needs to be improved, because at the moment the only piece to turn is the queen, so also without the possibility of choice.

The get_hash(board) function creates a string representation of the board, combining the values of all its cells, and returns the hash of this string. This is used to uniquely identify the state of the board.

The is_check_by_pos(pos, board, color) function checks whether the king is under check. Passes through all the opponent's pieces and checks if any of them can attack the given position of the king.

The find_king_for_board(color, board) function searches for the king of a given color on the board and returns its coordinates. If the king is not found, returns (-1, -1).

The get_available_moves_for_board(board, color) function finds all possible moves for all pieces of a given color, checking each move for a check for the king. Returns a list of valid moves.

The clone_board(board) function creates and returns a copy of the current state of the board.