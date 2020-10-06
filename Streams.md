## propStream

Properties for a stream

Translates into

    #property indicator_type1 |DRAW_NONE,DRAW_LINE,DRAW_SECTION,DRAW_HISTOGRAM,DRAW_HISTOGRAM2,DRAW_ARROW,DRAW_ZIGZAG,DRAW_FILLING,DRAW_BARS,DRAW_CANDLES,DRAW_COLOR_LINE,DRAW_COLOR_SECTION,DRAW_COLOR_HISTOGRAM,DRAW_COLOR_HISTOGRAM2,DRAW_COLOR_ARROW,DRAW_COLOR_ZIGZAG,DRAW_COLOR_BARS,DRAW_COLOR_CANDLES|
    #property indicator_color1 RoyalBlue
    #property indicator_width1 1
    #property indicator_style1 |STYLE_SOLID,STYLE_DASH,STYLE_DOT,STYLE_DASHDOT,STYLE_DASHDOTDOT|
    #property indicator_label1 "Name"

## highestArrayMT5

Finds the highest value in the array.

Translates into

    int highestIndex = ArrayMaximum(array, start, count);
    double highest = array[highestIndex];

## lowestArrayMT5

Finds the lowest value in the array.

Translates into

    int lowestIndex = ArrayMinimum(array, start, count);
    double lowest = array[lowestIndex];

## createArrowStreamMT5

Create an arrows stream.

Translates into

    SetIndexBuffer(id, buffer, INDICATOR_DATA);
    PlotIndexSetInteger(id, PLOT_DRAW_TYPE, DRAW_ARROW);
    PlotIndexSetInteger(id, PLOT_ARROW, code);
    PlotIndexSetInteger(id, PLOT_ARROW_SHIFT, 5);

## createColorStreamMT5

Create a color stream.

Translates into

    SetIndexBuffer(id, stream, INDICATOR_COLOR_INDEX);