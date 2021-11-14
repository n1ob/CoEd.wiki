Welcome to the CoEd wiki!

### Expression Completer
Expression completion works with a 2 Character prefix automatic scanning.
It can also be instantly triggered by Ctrl+Space. Most types 
The terms are organized in a tree structure to model dependent sub-terms.

### Geometry Identifier
A GeoId ('1.s') consists of 2 parts. The first part is the geometry index and the second part is the Point Position. In this example it's the starting point of Edge1. This element can be programmatically found under sketch.Geometry[0].
  
_PointPos lets us refer to different aspects of a piece of geometry. sketcher::none refers_
_to an edge itself (eg., for a Perpendicular constraint on two lines). sketcher::start and_
_sketcher::end denote the endpoints of lines or bounded curves.  sketcher::mid denotes_
_geometries with geometrical centers (eg., circle, ellipse). Bare points use 'start'.  More_
_complex geometries like parabola focus or b-spline knots use InternalAlignment constraints_
_in addition to PointPos._
> enum PointPos { none    = 0,
>                 start   = 1,
>                 end     = 2,
>                 mid     = 3 }

### Issues
The Issue:

    Traceback (most recent call last):
      File "/home/mac/SharedData/FC_common/coed.FCMacro.py", line 25, in <module>
        from co_lib.co_base.co_cmn import wait_cursor, ObjType
      File "/home/mac/SharedData/FC_common/co_lib/co_base/co_cmn.py", line 27, in <module>
        from co_lib.co_base.co_config import CfgFonts, CfgColors
      File "/home/mac/SharedData/FC_common/co_lib/co_base/co_config.py", line 25, in <module>
        from .co_logger import xp, xps, flow, _cf
    <class 'SyntaxError'>: annotated name '__perf_start' can't be global (co_logger.py, line 334)

https://stackoverflow.com/questions/675 ... -be-global   

My FC 0.19 did come with python 3.8.6, so that was the base I used.
I noticed that you are using python 3.7.3
Looks like my version is tolerating this issue. But since annotations are not vital they can be removed.
