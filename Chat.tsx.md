# File Summary
This file controls the rendering on the 'Chat' menu tab.

***

## Variables
**AllMessages**:

_Code Usage_

`let AllMessages: IChatObject[] = [];`

***

**Chat**: __Exported__

the primary use of **Chat** is to return a DOM Object for use in the Chat tab of the UI.

_Code Usage_

<details>
<summary>Click to view the DOM Summary of **Chat**</summary>

```
    <PageMain>
      <Tracking/>
      <PageTitle>
        <SelectWrap>
          <Select/>
        </SelectWrap>
        <PageTitleRight>
          <Icon>
            <FaMicrophone></FaMicrophone>
          </Icon>
          <Icon>
            <FaCommentAlt></FaCommentAlt>
          </Icon>
          <Icon>
            <FaUserAlt></FaUserAlt>
          </Icon>
        </PageTitleRight>
      </PageTitle>
      <PageContent>
        <CurrentlyConnected>
        </CurrentlyConnected>
        <ChatMessages>
          <ScrollTo/>
        </ChatMessages>
        <ChatInput/>
      </PageContent>
    </PageMain>
```
</details>

***

**ChatMessages**:

_Code Usage_

```
const ChatMessages = styled.div`
  display: flex;
  flex-wrap: wrap;
  & > div {
    flex: 1;
  }
  overflow: auto;
  margin-bottom: 45px;
`;
```

***

**CurrentlyConnected**:

_Code Usage_

```
const CurrentlyConnected = styled.div`
  width: 100%;
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: min-content;
`;
```

***

**ScrollTo**:

_Code Usage_

***

**StyledA**:

_Code Usage_