## CustomIndicator

Creates custom indicator

Translates into

    handle = iCustom(_Symbol, _Period, "::Indicators\\indicatorName", params);

## IndicatorReleaseClipboard, IndicatorRelease

Releases the indicator handle.

Translates into

    IndicatorRelease(indicator_handle);

## CopyBuffer

Copy buffer data

Translates into

    double buffer[count];
    if (CopyBuffer(indicator_handle, buffer_num, start_pos_or_time, count, buffer) == count)
    {
    }

## stochasticMT5

Create stochastic indicator.

Translates into

    handle = iStochastic(_Symbol, _Period, stoch_k, stoch_d, stoch_slowing, |MODE_SMA,MODE_EMA,MODE_SMMA,MODE_LWMA|, |STO_LOWHIGH,STO_CLOSECLOSE|);

## atrMT5

Create ATR indicator.

Translates into

    handle = iATR(_Symbol, _Period, length);

## adxMT5

Create ADX indicator.

Translates into

    handle = iADX(_Symbol, _Period, adx_period);

## averagesMT5

Creates averages indicator.

Translates into

    handle = iMA(_Symbol, _Period, ma_period, ma_shift, |MODE_SMA,MODE_EMA,MODE_SMMA,MODE_LWMA|, |PRICE_CLOSE,PRICE_OPEN,PRICE_HIGH,PRICE_LOW,PRICE_MEDIAN,PRICE_TYPICAL,PRICE_WEIGHTED|);

## StochasticOutput

Lookup for the stochastic output stream.

Translates into

    |MAIN_LINE,SIGNAL_LINE|

## createInternalStreamMT5

Create internal stream

Translates into

    SetIndexBuffer(id, stream, INDICATOR_CALCULATIONS);

## createStreamMT5

Create a stream

Translates into

    SetIndexBuffer(id, stream, INDICATOR_DATA);
    PlotIndexSetInteger(id, PLOT_DRAW_TYPE, |DRAW_NONE,DRAW_LINE,DRAW_SECTION,DRAW_HISTOGRAM,DRAW_HISTOGRAM2,DRAW_ARROW,DRAW_ZIGZAG,DRAW_FILLING,DRAW_BARS,DRAW_CANDLES,DRAW_COLOR_LINE,DRAW_COLOR_SECTION,DRAW_COLOR_HISTOGRAM,DRAW_COLOR_HISTOGRAM2,DRAW_COLOR_ARROW,DRAW_COLOR_ZIGZAG,DRAW_COLOR_BARS,DRAW_COLOR_CANDLES|);
    PlotIndexSetInteger(id, PLOT_LINE_COLOR, clr);
    PlotIndexSetString(id, PLOT_LABEL, name);

## rsiMT5

Creates RSI indicator.

Translates into

    handle = iRSI(_Symbol, _Period, rsi_period, |PRICE_CLOSE,PRICE_OPEN,PRICE_HIGH,PRICE_LOW,PRICE_MEDIAN,PRICE_TYPICAL,PRICE_WEIGHTED|);

## macdMT5

Creates MACD indicator.

Translates into

    handle = iMACD(_Symbol, _Period, fast_ema_period, slow_ema_period, signal_period, |PRICE_CLOSE,PRICE_OPEN,PRICE_HIGH,PRICE_LOW,PRICE_MEDIAN,PRICE_TYPICAL,PRICE_WEIGHTED|);

## momentumMT5

Creates Momentum indicator.

Translates into

    handle = iMomentum(_Symbol, _Period, mom_period, |PRICE_CLOSE,PRICE_OPEN,PRICE_HIGH,PRICE_LOW,PRICE_MEDIAN,PRICE_TYPICAL,PRICE_WEIGHTED|);

## cciMT5

Creates CCI indicator.

Translates into

    handle = iCCI(_Symbol, _Period, mom_period, |PRICE_CLOSE,PRICE_OPEN,PRICE_HIGH,PRICE_LOW,PRICE_MEDIAN,PRICE_TYPICAL,PRICE_WEIGHTED|);

## maOnArrayMT5

Moving average on array.

Translates into

    #include <MovingAverages.mqh>
    void MAOnArray(const int rates_total, const int prev_calculated, int sourceFirst, ENUM_MA_METHOD method, int period, double& in[], double& out[])
    {
       if (period == 1)
       {
          for (int pos = sourceFirst; pos < rates_total; ++pos)
          {
             out[pos] = in[pos];
          }
          return;
       }
       int weightsum;
       switch (method)
       {
          case MODE_SMA:
             SimpleMAOnBuffer(rates_total, prev_calculated, sourceFirst, period, in, out);
             break;
          case MODE_EMA:
             ExponentialMAOnBuffer(rates_total, prev_calculated, sourceFirst, period, in, out);
             break;
          case MODE_SMMA:
             SmoothedMAOnBuffer(rates_total, prev_calculated, sourceFirst, period, in, out);
             break;
          case MODE_LWMA:
             LinearWeightedMAOnBuffer(rates_total, prev_calculated, sourceFirst, period, in, out, weightsum);
             break;
       }
    }

## sarMT5

Create PSAR indicator

Translates into

    handle = iSAR(_Symbol, _Period, step, maximum);

## wprMT5

Create WPR indicator

Translate into

    handle = iWPR(_Symbol, _Period, calc_period);

## adMT5

Create AD indicator

Translates into

    handle = iAD(_Symbol, _Period, |VOLUME_TICK,VOLUME_REAL|);

## bandsMT5

Create Bands indicator

Translates into

    handle = iBands(_Symbol, _Period, bb_period, bb_shift, bb_deviation, |PRICE_CLOSE,PRICE_OPEN,PRICE_HIGH,PRICE_LOW,PRICE_MEDIAN,PRICE_TYPICAL,PRICE_WEIGHTED|);

## demarkerMT5

DeMarket indicator

Translates into

    handle = iDeMarker(_Symbol, _Period, demarker_period);

## osmaMT5

OsMA indicator

Translates into

    handle = iOsMA(_Symbol, _Period, fast_ema_period, slow_ema_period, signal_period, |PRICE_CLOSE,PRICE_OPEN,PRICE_HIGH,PRICE_LOW,PRICE_MEDIAN,PRICE_TYPICAL,PRICE_WEIGHTED|);