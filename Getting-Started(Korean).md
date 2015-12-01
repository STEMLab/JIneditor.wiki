1. 새로운 프로젝트 생성
   >File - New 버튼으로 새로운 프로젝트를 생성합니다.


2. 층 정보 생성
   >a) File - Building Property - Floor를 선택합니다.

   >b) New버튼을 선택하여 새로운 층의 정보를 생성할 수 있습니다.

   >c) 층의 이름, 2개의 기준점과 바닥, 천장, 문의 높이, Floor Plan 이미지를 입력하여 생성을 완료합니다.

3. 층 변경
   >Toolbar의 오른쪽 위에 있는 콤보박스에서 다른 층으로 변경할 수 있습니다.

4. SpaceLayer 생성
   >a) Edit - SpaceLayers를 선택합니다.

   >b) New버튼을 선택하여 새로운 SpaceLayer를 생성할 수 있습니다.


5. SpaceLayer 변경
   >Toolbar의 위쪽 중간에 있는 콤보박스를 선택하여 SpaceLayer를 변경할 수 있습니다.

6. CellSpace 생성
   >Edit - Create Item - CellSpace 또는 Toolbar의 CellSpace 버튼을 선택합니다.

   >a) 2개의 점을 먼저 마우스 왼쪽버튼으로 추가합니다.

   >b) 2개의 점으로 이루어진 선에 점을 추가합니다.

   >c) 선에 새로운 점을 추가하거나, 점을 드래그하여 원하는 모양의 기하를 만듭니다.

   >d) Enter키를 눌러 CellSpace 생성을 완료합니다.

7. 문(CellSpaceBoundary) 생성
   >Edit - Create Item - Door(CellSpaceBoundary) 또는 Toolbar의 Door(CellSpace)버튼을 선택합니다.

   >문을 생성할 벽에 2개의 점을 추가합니다.

   >- 현재 버전에서는 벽의 기하가 정확히 수직이거나 수평선일 경우에만 문(또는 벽)의 CellSpaceBoundary가 생성되는 문제점이 있습니다.

8. State 생성
   >Edit - Create Item - State 또는 Toolbar의 State 버튼을 선택합니다.

   >a) 마우스 왼쪽 버튼으로 State를 추가합니다.

   >b) Esc 버튼을 눌러 State 생성을 종료합니다.

9. Transition 생성
   >Edit - Create Item - Transition 또는 Toolbar의 Transition 버튼을 선택합니다.

   >a) 2개의 State를 선택하여 Transition을 생성합니다.

   >b) Esc 버튼을 눌러 Transition 생성을 종료합니다.

10. Duality 적용
   >a) 원하는 요소(CellSpace, CellSpaceBoundary, State, Transition)을 선택합니다.

   >b) 마우스 오른쪽 버튼을 눌러 Duality를 선택하고 대응하는 요소를 선택합니다.(CellSpace - State, CellSpaceBoundary - Transition)

11. InterLayerConnection 생성
   >Edit - Create Item - InterLayerConnection을 선택합니다.

   >a) State를 선택하고 Enter키를 누릅니다.(Ctrl키로 여러 State를 선택할 수 있습니다.)

   >b) State를 선택하고 Enter키를 누릅니다.(Ctrl키로 여러 State를 선택할 수 있습니다.)

   >c) Topology를 선택하고 Comment를 입력 후 OK버튼을 눌러 InterLayerConnection을 생성합니다.

12. Export to IndoorGML Document
   >File - Export - IndoorGML을 선택합니다.

   >Dialog에서 2D나 3D(Extrude)중 출력할 기하의 타입을 선택합니다.
