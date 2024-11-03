## 개요

이 문서에서는 **대시보드 상세 페이지**에 구현된 `Drag and Drop (DnD)` 기능을 설명합니다. 사용된 주요 라이브러리는 `@hello-pangea/dnd`이며, 이를 활용하여 대시보드의 컬럼(Card Column)과 카드(Card)를 쉽게 이동할 수 있도록 구현하였습니다. 이를 통해 사용자들은 카드의 우선순위를 조정하거나 작업 위치를 변경하는 등의 작업을 직관적으로 수행할 수 있습니다.

## 주요 기능

### 1. DragDropContext와 Droppable의 사용

- **DragDropContext**: `DragDropContext`는 드래그 앤 드롭 기능의 루트 컴포넌트로, 사용자가 카드나 컬럼을 드래그하여 이동할 때 전체적인 상태 변화를 관리합니다.
- **Droppable**: `Droppable`은 드래그 가능한 요소를 포함할 수 있는 영역을 정의합니다. 대시보드에서 각 컬럼은 `Droppable`로 감싸져 있으며, 이는 사용자가 카드를 이동할 수 있는 대상 영역을 의미합니다.

```jsx
<DragDropContext onDragEnd={onDragEnd}>
  <Droppable droppableId="columns" direction="horizontal" type="COLUMN">
    {(provided) => (
      <div {...provided.droppableProps} ref={provided.innerRef}>
        {/* 컬럼 리스트 */}
        {columnList.map((column) => (
          <ColumnList key={column.id} columnId={column.id} />
        ))}
        {provided.placeholder}
      </div>
    )}
  </Droppable>
</DragDropContext>
```

### 2. 카드 드래그 및 드롭 구현 (`onDragEnd` 함수)

드래그가 끝날 때 호출되는 **onDragEnd** 함수에서는 드래그한 카드의 위치 정보를 통해 컬럼이나 카드 리스트를 업데이트합니다. 이 함수는 **DropResult** 객체를 받아서 이동된 카드의 출발 위치와 목적지를 파악하고, 조건에 따라 이동을 처리합니다.

- **`source`와 `destination`**: 드래그한 카드의 출발 위치(`source`)와 도착 위치(`destination`)를 이용하여 올바른 컬럼 간 카드 이동을 수행합니다.
- **동일 컬럼 내 이동 방지**: 출발지와 도착지가 동일할 경우, 사용자에게 에러 메시지를 표시하여 잘못된 이동을 방지합니다.

```tsx
const onDragEnd = async (result: DropResult) => {
  const { destination, source, draggableId, type } = result;

  if (!destination) return;
  if (destination.droppableId === source.droppableId) {
    toast.error("카드는 다른 컬럼으로만 이동 가능합니다.");
    return;
  }

  // 카드 이동 처리 로직
  const cardId = parseInt(draggableId.split("-")[1]);
  // 데이터 상태 업데이트 등 수행
};
```

### 3. 컬럼과 카드 데이터 업데이트

`onDragEnd` 함수는 카드가 실제로 이동되었을 때 컬럼과 카드의 데이터를 업데이트하기 위해 사용됩니다. 먼저, 이동된 카드의 정보를 가져오고, 이를 컬럼 간에 이동시켜 상태를 업데이트합니다. 이 과정에서 카드 데이터를 서버에 저장하기 위해 **Axios**를 사용하여 **PUT 요청**을 보냅니다.

```tsx
await axios.put(`/api/cards/${cardId}`, {
  columnId: destinationColumnId,
  ...cardToMove,
});
```

### 4. 드래그 시 실시간 UI 업데이트

카드나 컬럼의 이동 시, 상태를 직접적으로 업데이트하여 실시간으로 UI에 반영되도록 합니다. 이동 중에 각 컬럼의 카드 리스트가 변경되면서 드래그한 위치에 바로 반영되도록 설계되어 있어 사용자에게 자연스러운 경험을 제공합니다.

- **상태 업데이트**: 카드가 이동될 때 `useState`와 `useAtom`을 이용해 컬럼과 카드 리스트의 상태를 변경합니다. 이때, `columnCardsAtom`을 사용하여 전체적인 카드 상태를 중앙에서 관리합니다.

```tsx
setColumnCards(updatedColumnCards);
setColumnList(updatedColumnList);
```

## 인터랙션 디테일

- **에러 처리**: 사용자가 카드 이동 중 문제가 발생할 경우, 예를 들어 네트워크 문제가 생기거나 서버 업데이트가 실패하면 `toast` 라이브러리를 이용해 에러 메시지를 표시합니다. 이를 통해 사용자는 카드 이동이 실패했음을 즉시 알 수 있습니다.
- **카드 추가 기능**: 각 컬럼에는 카드를 추가할 수 있는 버튼이 있으며, 이를 통해 새로운 카드를 추가할 수 있습니다. 이 기능은 드래그 앤 드롭과 함께 사용되어 효율적인 작업 관리를 돕습니다.

## 유의 사항

1. **컬럼 내 동일한 위치로의 이동 방지**: 사용자가 드래그한 카드의 출발 위치와 도착 위치가 동일한 경우에는 이동을 방지하고 에러 메시지를 표시합니다.
2. **무한 스크롤 구현**: 컬럼 내 카드가 많아질 경우 스크롤을 통해 추가적인 카드를 불러올 수 있도록 무한 스크롤 기능을 적용하였습니다. `IntersectionObserver`를 사용하여 마지막 요소가 보일 때 추가 데이터를 요청합니다.
3. **성능 최적화**: 카드의 드래그와 드롭 시, 잦은 리렌더링을 방지하기 위해 상태를 효율적으로 관리하며, `memo`를 활용하여 불필요한 리렌더링을 최소화하였습니다.

## 사용된 주요 라이브러리

- **@hello-pangea/dnd**: Drag and Drop 구현을 위한 라이브러리로, 사용자의 카드 이동을 직관적으로 관리합니다.
- **Axios**: 카드 데이터를 서버로부터 불러오고 업데이트하는 데 사용됩니다.
- **toast**: 사용자 인터페이스에서 피드백을 제공하기 위해 사용됩니다.
- **React IntersectionObserver**: 무한 스크롤 기능을 구현하기 위해 사용됩니다.

## 결론

`Drag and Drop` 기능은 대시보드에서 카드와 컬럼을 자유롭게 이동하며 관리할 수 있게 해주는 강력한 기능입니다. 사용자가 직관적으로 카드의 우선순위를 변경하거나 작업을 분류할 수 있도록 하여, 대시보드의 사용성을 크게 개선하였습니다. 위에서 설명한 구현 방법과 인터랙션을 통해 더 효율적이고 직관적인 대시보드 환경을 제공할 수 있기를 기대합니다.

자세한 구현 코드와 각 기능의 예시는 GitHub 코드 리포지토리에서 확인해 주세요.

