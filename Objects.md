## createTextObject

Creates OBJ_TEXT

Translates into

    string id = IndicatorObjPrefix + "textId";
    if (ObjectFind(chart_ID, id) == -1)
    {
        if (ObjectCreate(chart_ID, name, OBJ_TEXT, sub_window, time, price))
        {
            ObjectSetString(chart_ID,name,OBJPROP_FONT,font); 
            ObjectSetInteger(chart_ID,name,OBJPROP_FONTSIZE,font_size); 
            ObjectSetDouble(chart_ID,name,OBJPROP_ANGLE,angle); 
            ObjectSetInteger(chart_ID,name,OBJPROP_ANCHOR,|ANCHOR_LEFT_UPPER,ANCHOR_LEFT,ANCHOR_LEFT_LOWER,ANCHOR_LOWER,ANCHOR_RIGHT_LOWER,ANCHOR_RIGHT,ANCHOR_RIGHT_UPPER,ANCHOR_UPPER,ANCHOR_CENTER|); 
            ObjectSetInteger(chart_ID,name,OBJPROP_COLOR,clr); 
            ObjectSetInteger(chart_ID,name,OBJPROP_BACK,back); 
            ObjectSetInteger(chart_ID,name,OBJPROP_SELECTABLE,selection); 
            ObjectSetInteger(chart_ID,name,OBJPROP_SELECTED,selection); 
            ObjectSetInteger(chart_ID,name,OBJPROP_HIDDEN,hidden); 
            ObjectSetInteger(chart_ID,name,OBJPROP_ZORDER,z_order); 
        }
    }
    ObjectSetString(chart_ID,name,OBJPROP_TEXT,text); 

## createRectangleObjectMT5
Create OBJ_RECT.

Translates into

    string id = IndicatorObjPrefix + "textId";
    if (ObjectFind(chart_ID, id) == -1)
    {
       if (ObjectCreate(chart_ID, id, OBJ_RECTANGLE, sub_window, time1, price1, time2, price2))
       {
          ObjectSetInteger(chart_ID, id, OBJPROP_COLOR, clr);
          ObjectSetInteger(chart_ID, id, OBJPROP_STYLE, style);
          ObjectSetInteger(chart_ID, id, OBJPROP_WIDTH, width);
          ObjectSetInteger(chart_ID, id, OBJPROP_FILL, fill);
          ObjectSetInteger(chart_ID, id, OBJPROP_BACK, back);
          ObjectSetInteger(chart_ID, id, OBJPROP_SELECTABLE, selection);
          ObjectSetInteger(chart_ID, id, OBJPROP_SELECTED, selection);
          ObjectSetInteger(chart_ID, id, OBJPROP_HIDDEN, hidden);
          ObjectSetInteger(chart_ID, id, OBJPROP_ZORDER, z_order);
       }
    }
    ObjectSetInteger(chart_ID, id, OBJPROP_TIME, 0, time1);
    ObjectSetDouble(chart_ID, id, OBJPROP_PRICE, 0, price1);
    ObjectSetInteger(chart_ID, id, OBJPROP_TIME, 1, time2);
    ObjectSetDouble(chart_ID, id, OBJPROP_PRICE, 1, price2);

## createTrendObjectMT5

Creates OBJ_TREND.

Translates into

    string id = IndicatorObjPrefix + "textId";
    if (ObjectFind(chart_ID, id) == -1)
    {
       if (ObjectCreate(chart_ID, id, OBJ_TREND, sub_window, time1, price1, time2, price2))
       {
          ObjectSetInteger(chart_ID, id, OBJPROP_COLOR, clr);
          ObjectSetInteger(chart_ID, id, OBJPROP_STYLE, style);
          ObjectSetInteger(chart_ID, id, OBJPROP_WIDTH, width);
          ObjectSetInteger(chart_ID, id, OBJPROP_FILL, fill);
          ObjectSetInteger(chart_ID, id, OBJPROP_BACK, back);
          ObjectSetInteger(chart_ID, id, OBJPROP_SELECTABLE, selection);
          ObjectSetInteger(chart_ID, id, OBJPROP_SELECTED, selection);
          ObjectSetInteger(chart_ID, id, OBJPROP_RAY_LEFT, ray_left);
          ObjectSetInteger(chart_ID, id, OBJPROP_RAY_RIGHT, ray_right);
          ObjectSetInteger(chart_ID, id, OBJPROP_HIDDEN, hidden);
          ObjectSetInteger(chart_ID, id, OBJPROP_ZORDER, z_order);
       }
    }
    ObjectSetInteger(chart_ID, id, OBJPROP_TIME, 0, time1);
    ObjectSetDouble(chart_ID, id, OBJPROP_PRICE, 0, price1);
    ObjectSetInteger(chart_ID, id, OBJPROP_TIME, 1, time2);
    ObjectSetDouble(chart_ID, id, OBJPROP_PRICE, 1, price2);

## ObjectSetTextMT5

ObjectSetText for backward compatibility with MT4.

Translates into

    void ObjectSetText(string id, string text, int fontSize, string font, color clr)
    {
       ObjectSetString(0, id, OBJPROP_TEXT, text);
       ObjectSetString(0, id, OBJPROP_FONT, font);
       ObjectSetInteger(0, id, OBJPROP_FONTSIZE, fontSize);
       ObjectSetInteger(0, id, OBJPROP_COLOR, clr);
    }

## createRectangleLabelMT5

Create rectangle label object.

Translates into

    string id = IndicatorObjPrefix + "textId";
    if (ObjectFind(chart_ID, id) == -1)
    {
       if (ObjectCreate(chart_ID, id, OBJ_RECTANGLE, sub_window, time1, price1, time2, price2))
       {
          ObjectSetInteger(chart_ID, id, OBJPROP_COLOR, clr);
          ObjectSetInteger(chart_ID, id, OBJPROP_STYLE, style);
          ObjectSetInteger(chart_ID, id, OBJPROP_WIDTH, width);
          ObjectSetInteger(chart_ID, id, OBJPROP_FILL, fill);
          ObjectSetInteger(chart_ID, id, OBJPROP_BACK, back);
          ObjectSetInteger(chart_ID, id, OBJPROP_SELECTABLE, selection);
          ObjectSetInteger(chart_ID, id, OBJPROP_SELECTED, selection);
          ObjectSetInteger(chart_ID, id, OBJPROP_HIDDEN, hidden);
          ObjectSetInteger(chart_ID, id, OBJPROP_ZORDER, z_order);
       }
    }
    ObjectSetInteger(chart_ID, id, OBJPROP_TIME, 0, time1);
    ObjectSetDouble(chart_ID, id, OBJPROP_PRICE, 0, price1);
    ObjectSetInteger(chart_ID, id, OBJPROP_TIME, 1, time2);
    ObjectSetDouble(chart_ID, id, OBJPROP_PRICE, 1, price2);