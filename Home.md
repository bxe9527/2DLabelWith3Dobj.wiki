Welcome to the 2DLabelWith3Dobj wiki!

private Vector2 WorldToUIPoint(Vector3 worldGo) 
{
    Vector2 pos; RectTransformUtility.ScreenPointToLocalPointInRectangle(uiCanvas.GetComponent(), Camera.main. 
       ().WorldToScreenPoint(worldGo), Camera.main, out pos); 
     return pos;
 }