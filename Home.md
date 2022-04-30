### Rules

- 1. Any live cell with fewer than two live neighbours dies, as if by underpopulation.
- 2. Any live cell with two or three live neighbours lives on to the next generation.
- 3. Any live cell with more than three live neighbours dies, as if by overpopulation.
- 4. Any dead cell with exactly three live neighbours becomes a live cell, as if by reproduction.



```
10 PRINT "GAME OF LIFE"
20 DIM A(20,20)
30 FOR I=1 TO 20
40 FOR J=1 TO 20
50 READ A(I,J)
60 NEXT J
70 NEXT I
80 FOR I=1 TO 20
90 FOR J=1 TO 20
100 IF A(I,J)=1 THEN COLOR 3:LOCATE I,J:PRINT "*"
110 NEXT J
120 NEXT I
130 COLOR 7:LOCATE 1,1
140 END
```

```
; game of life in z80 opcodes ; 
; input: 
; a = number of iterations ; 
; output: 
; hl = address of game board ; 
; game board is a 2-dimensional array of bytes, 
; with dimensions given by constants BOARD_WIDTH and BOARD_HEIGHT ; 
; game board is stored in row-major order, 
; i.e. row 0 is at hl, row 1 is at hl+BOARD_WIDTH, etc. ld hl, game_board 
; load game board address ld a, iterations 
; load number of iterations game_of_life: 
; game loop ; ... ; ; 
; update game board ; ; ... ; ; 
; check for end condition ; ; ... 
; dec a 
; decrement iteration count jr nz, game_of_life 
; continue if not done ; ; 
; done ; ; ...
```

```
-- Conway's Game of Life in Pascal
-- Variables

var
  world: array of array of boolean;
  width, height, generation: integer;

-- Procedure to initialize the world

procedure initializeWorld(width, height: integer);
var
  x, y: integer;
begin
  setLength(world, width, height);
  for x := 0 to width - 1 do
  begin
    for y := 0 to height - 1 do
    begin
      world[x, y] := false;
    end;
  end;
end;

-- Procedure to set a cell to alive or dead

procedure setCell(x, y, value: integer);
begin
  if value = 0 then
    world[x, y] := false
  else
    world[x, y] := true;
end;

-- Procedure to get the number of alive neighbours for a cell

function getNumAliveNeighbours(x, y: integer): integer;
var
  i, j, count: integer;
begin
  count := 0;
  for i := -1 to 1 do
  begin
    for j := -1 to 1 do
    begin
      if (i <> 0) or (j <> 0) then
      begin
        if world[(x + i + width) mod width, (y + j + height) mod height] then
          inc(count);
      end;
    end;
  end;
  result := count;
end;

-- Procedure to generate the next generation

procedure generate;
var
  x, y, aliveNeighbours: integer;
begin
  for x := 0 to width - 1 do
  begin
    for y := 0 to height - 1 do
    begin
      aliveNeighbours := getNumAliveNeighbours(x, y);
      if world[x, y] then
      begin
        if (aliveNeighbours < 2) or (aliveNeighbours > 3) then
          world[x, y] := false;
      end
      else
      begin
        if aliveNeighbours = 3 then
          world[x, y] := true;
      end;
    end;
  end;
  inc(generation);
end;

-- Procedure to print the world

procedure printWorld;
var
  x, y: integer;
begin
  writeln('Generation: ', generation);
  for y := 0 to height - 1 do
  begin
    for x := 0 to width - 1 do
    begin
      if world[x, y] then
        write('O')
      else
        write(' ');
    end;
    writeln;
  end;
end;

-- Main program

begin
  width := 40;
  height := 20;
  generation := 0;
  initializeWorld(width, height);
  setCell(1, 2, 1);
  setCell(2, 2, 1);
  setCell(3, 2, 1);
  while true do
  begin
    printWorld;
    generate;
    sleep(200);
  end;
end.
```