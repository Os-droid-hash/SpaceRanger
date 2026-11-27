==============================================================================
 EARTH RANGER
 A text-mode arcade shooter with turn-based multiplayer, in x86 Assembly (MASM)
==============================================================================

 Course     : EL-2003 Computer Organization and Assembly Language (COAL) Lab
 Semester   : Fall 2026
 University : FAST-NU (National University of Computer and Emerging Sciences),
              Karachi Campus
 Group ID   : 19
 Section    : BCS-3C
 Instructor : Muhammad Owais

 Members    : Fatima Javed (Group Leader)   25K-0594
              Osailah Atif                  25K-0789


------------------------------------------------------------------------------
 1. WHAT IS IN THIS ZIP
------------------------------------------------------------------------------

   EarthRangerShort.asm   The complete source code (single file)
   readme.txt             This file

 The program uses only MASM and the Irvine32 library. It reads no data files
 and writes none. There are no invoke, proto or Windows API calls.


------------------------------------------------------------------------------
 2. ABOUT THE GAME
------------------------------------------------------------------------------

 You fly a plane along the bottom of the console. Meteors fall towards Earth.
 Shoot them before they hit your plane or reach the ground. You have 3 lives.
 The more meteors you destroy, the faster they fall.

 Up to 5 players can take turns on the same keyboard. After every turn the
 scores are sorted, and a leaderboard (highest score first) is shown at the
 end of the session. Scores are kept in memory only, so they are lost when
 the program exits.


------------------------------------------------------------------------------
 3. REQUIREMENTS
------------------------------------------------------------------------------

   - Windows (32-bit or 64-bit; the program itself is a 32-bit console app)
   - Visual Studio 2022 with the "Desktop development with C++" workload
     (this installs MASM, ml.exe, and the linker)
   - Kip Irvine's Irvine32 library (from the book "Assembly Language for
     x86 Processors", 8th edition: kipirvine.com/asm)
   - A console window of at least 80 columns x 30 rows (see Section 6)


------------------------------------------------------------------------------
 4. HOW TO ASSEMBLE AND RUN (VISUAL STUDIO 2022)
------------------------------------------------------------------------------

 A. Install Irvine32 (one time)
    1. Download and extract the Irvine32 library files, for example to
       C:\Irvine
    2. Make sure this folder contains Irvine32.inc, Irvine32.lib and
       Macros.inc (and SmallWin.inc).

 B. Create the project
    1. Use the Irvine "Project32_VS2022" template from the book's website,
       or create a new empty C++ project and follow steps 2 to 7 below.
    2. Set the platform (top toolbar) to  x86  (NOT x64).
    3. Right-click the project > Build Dependencies > Build Customizations
       and tick  masm(.targets).
    4. Right-click the project > Add > Existing Item and add
       EarthRangerShort.asm. Check that its Item Type is "Microsoft Macro
       Assembler".
    5. Project Properties > Microsoft Macro Assembler > General >
       Include Paths:  C:\Irvine
    6. Project Properties > Linker > General > Additional Library
       Directories:  C:\Irvine
       Project Properties > Linker > Input > Additional Dependencies: add
       Irvine32.lib  (and  kernel32.lib  user32.lib  if not already listed).
    7. Project Properties > Linker > System > SubSystem:  Console
       Project Properties > Linker > Advanced > Image Has Safe Exception
       Handlers:  No (/SAFESEH:NO)

 C. Build and run
    1. Build > Build Solution  (Ctrl+Shift+B).  There should be 0 errors.
    2. Debug > Start Without Debugging  (Ctrl+F5).  A console window opens
       and the game starts.

 Command-line alternative (Developer Command Prompt for VS 2022, x86):

       ml /c /coff /Zi /I C:\Irvine EarthRangerShort.asm
       link /SUBSYSTEM:CONSOLE /SAFESEH:NO EarthRangerShort.obj ^
            C:\Irvine\Irvine32.lib kernel32.lib user32.lib
       EarthRangerShort.exe

 (If your Irvine32 folder is different, change C:\Irvine to match.)


------------------------------------------------------------------------------
 5. HOW TO PLAY
------------------------------------------------------------------------------

 Start-up
   1. The title screen appears. Press  0  to start.
   2. Enter the number of players (1 to 5). Invalid values are rejected and
      the question is asked again.
   3. Enter each player's name (up to 12 characters).
   4. A "Get ready: NAME, press any key to start..." screen appears before
      every turn.

 Controls (during a turn)
   A           Move the plane left   (stops at column 5)
   D           Move the plane right  (stops at column 59)
   SPACE       Fire a bullet         (at most 5 bullets on screen at once)
   ESC         Quit the program immediately

 Rules
   - Up to 3 meteors fall at the same time from random columns.
   - Shooting a meteor gives +1 point.
   - A meteor that touches the plane, or reaches the ground, costs 1 life.
   - You have 3 lives. When they are all gone, your turn ends and your score
     is saved.
   - Meteors fall faster after every 5 points (down to a minimum of
     3 ticks per step).
   - The HUD on the right of the play area shows the current player, score
     and lives.

 End of session
   - After the last player's turn the "GAME OVER - FINAL LEADERBOARD" screen
     shows the rank, name and score of every player, highest score first.
     Players with equal scores keep the order in which they played.
   - Press  R  to start a new session (title screen, new names), or any other
     key to quit.


------------------------------------------------------------------------------
 6. TROUBLESHOOTING
------------------------------------------------------------------------------

 "Cannot open include file 'Irvine32.inc'"
     The Include Path is wrong. Set it to the folder that contains
     Irvine32.inc (Section 4, step B5).

 "unresolved external symbol ... Clrscr / WriteString / ..."
     Irvine32.lib is not linked, or the platform is x64. Add Irvine32.lib
     to Additional Dependencies and set the platform to x86.

 "LNK2026: module unsafe for SAFESEH image"
     Set  Image Has Safe Exception Handlers  to  No  (Section 4, step B7).

 The screen looks broken or text wraps
     The console window is too small. Enlarge the window (at least 80x30),
     or maximise it, and restart the program.

 The game seems too fast or too slow
     Timing uses a 30 ms Delay per frame plus drawing time, so speed can
     differ slightly between computers.

 Windows Terminal shows a blinking cursor in the play area
     This is harmless. Run from the classic console host if it bothers you.


------------------------------------------------------------------------------
 7. PROGRAM STRUCTURE (QUICK MAP OF THE SOURCE)
------------------------------------------------------------------------------

 Data
   Obj STRUCT (x, y, active, pad)  shared by bullets[5] and meteors[3]
   names[5 x 13 bytes], scores[5 DWORDs]  parallel arrays for the players
   planeRows / blankRows / halfWidth  plane sprite, eraser and collision
   widths

 Main flow (procedure main)
   Randomize > ShowTitle > GetPlayers > per player: ShowReady, ResetGame,
   DrawScreen, game loop, SaveAndSortScore > ShowLeaderboard > replay or exit

 Game loop (once per ~30 ms tick)
   HandleInput > MoveBullets > SpawnMeteor > MoveMeteors > CheckBulletHits >
   CheckPlaneHits > DrawPlane > DrawHud > tick + 1

 Procedures (27 in total)
   Multiplayer : ShowTitle, GetPlayers, ShowReady, GetPlayerNamePtr,
                 SaveAndSortScore, ShowLeaderboard
   Screen      : DrawScreen, DrawHud, ResetGame, PutChar
   Drawing     : DrawRows, DrawPlane, ErasePlane, StampMeteor, DrawMeteor,
                 EraseMeteor, Boom
   Player      : HandleInput, FireBullet, MoveBullets
   Meteors     : SpawnMeteor, MoveMeteors, LoseLife, SpeedUp
   Collisions  : CheckBulletHits, CheckPlaneHits


------------------------------------------------------------------------------
 8. ASSEMBLY CONCEPTS USED
------------------------------------------------------------------------------

   - Registers, MOV / MOVZX, 8-bit and 32-bit mixing
   - Arithmetic: INC, DEC, ADD, SUB, NEG, MUL, DIV (remainder for tick MOD n)
   - Conditional jumps and loops: CMP with JE/JNE/JL/JG/JB/JA, LOOP, DEC/JNZ
   - STRUCT, arrays and indexed addressing: [esi * TYPE Obj], scores[ecx * 4]
   - Procedures and the stack: PROC / USES / CALL / RET, PUSH / POP
   - String primitive: REP MOVSB (copying and swapping names)
   - Irvine32: Clrscr, Gotoxy, WriteString, WriteChar, WriteDec, ReadChar,
     ReadKey, ReadDec, ReadString, SetTextColor, Delay, Randomize,
     RandomRange


------------------------------------------------------------------------------
 9. KNOWN LIMITATIONS
------------------------------------------------------------------------------

   - Scores and names are not saved to a file; they exist only while the
     program runs.
   - ESC quits the whole program, not just the current turn.
   - Pressing R after the leaderboard starts a fresh session, so the number
     of players and all names must be entered again.
   - Keyboard only; no sound or mouse support.


------------------------------------------------------------------------------
 10. CREDITS
------------------------------------------------------------------------------

   Fatima Javed  : core gameplay (plane, bullets, meteors, collisions, lives,
                   speed-up, HUD, explosion effect)
   Osailah Atif  : multiplayer layer (title and setup screens, player count
                   and names, turn manager, score storage, sorting,
                   leaderboard)
   Both          : integration, testing, final report, viva preparation

   Library : Irvine32 by Kip R. Irvine
   Book    : K. R. Irvine, Assembly Language for x86 Processors, 8th ed.,
             Pearson, 2019.

==============================================================================
