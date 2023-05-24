
## 230515 Large Data Handling

Attendees: Jim, Demetris, Ian

Purpose: Sync with Ian about plans and start discussing approaches for handling large data

Element workflows: Demetris is actively working on these.
- Ephys: ephys viewer (long duration and large number of timeseries vertically stacked)
- Ephys: waveform viewer (large numbers of timeseries overlaid)
- Ephys: spike raster (long duration and large number of series of timestamp markers vertically stacked)
- EEG: eeg viewer (long duration and large number of timeseries vertically stacked)
- Imaging: video viewer (large number of frames)
Outline of key features and challenges:
- For all element workflows: scale bar, large data handling, Bokeh? annotation tool, (later - streaming data)
- For Ephys and EEG: linked selection from layout, 1D annotation
- For Imaging: 2D annotation, linked selection from 2D ROI annotations to aggregated timeseries for each ROI.

Large data handling:
- Main issues/questions per data type:
- Videos:
  1. How fast can a user scrub/navigate through a video that is potentially bigger than available memory?
  2. Given 2D (x,y) annotated/selected ROIs (like circled neurons) in a particular frame or aggregate frame, how fast can we return the aggregated z-timeseries for each ROI?
- Timeseries:
  1. How can users efficiently visualize some useful representation of data that is potentially bigger than memory?
  2. How can users smoothly (with low-latency) zoom/pan through the data (over x-time and over y-channel) and retain interactive tools (e.g. hover)?
- Probable phases for large data handling task:
  - Setup benchmarking
    - Using simulated and real data (Demetris is actively working on this), create a benchmarking approach that captures not only the concrete (e.g. Python-JS comms) stuff, but more importantly the user experience. 
      - Where should large real data go?
      - Ian is happy to receive the Imaging data offered by Cai lab.
      - Jim suggests maybe Ian eventually copying the data and sending it along to Demetris and/or some server place for LTS (not urgent). Maybe after this grant we can seek funds for maintenance of performance testing server.
    - We have to codify “useable by a user” and have a system to report how the metrics change with different iterations and approaches to large data handling. 
    - This will likely include some semi-automated in-browser benchmarks like playwright testing that records frame rate (for the case of video scrubbing) given some type of simulated user interaction.
    - Hopefully the benchmarking infrastructure remains in place and useful beyond the grant timeline.
  - Find a solution for most of the dataset sizes (probably up to some point)
    - This involves understanding the distribution of dataset sizes (Demetris is actively working on this)
    - See more in ‘Potential solution approaches’ below
  - If there is one, find the point of diminishing returns with the solution from step #2 and then explore a complementary/compromise solution for dataset sizes beyond this point.
- Potential solution approaches
  - Raw performance approaches:
    - Bokeh (non-WebGL)
    - Bokeh with WebGL
      - Recently, it has been suggested that anyone working with timeseries should be using Bokeh with WebGL.
      - Ian: Currently, no WebGL support for images/videos in Bokeh, but it would be a small effort to try this.
        - TODO: try out WebGL support for images/videos in Bokeh, at least for benchmarking purposes. Bill it to CZI.
    - Decimation
      - e.g. with HoloViews recent work with Largest Triangle Three Buckets (LTTB).
      - This approach is good for very long timeseries if you care about the envelope, but if you have brief, high-amplitude noise then this is suboptimal as you will only see the envelope rather than the actual signal. 
        - follow up question to JB: so it would be good for raw ephys where we have brief, high-amplitude spikes?
        - Yes, it would preserve the spikes much better than random or strided sampling. Good point!
    - Datashading
      - Useful for viewing both the outliers and the central tendency in a  long time series (not just the envelope) as well as to disambiguate a lot of overlapping timeseries with potentially a small number of groupings.
  - Orthogonal approaches:
    - Scrubber / Minimap: 
      - In the case of a Minimap - see some useful derived representation that spans the full dataset and assists with drill-down within a separate, primary display window that shows a subset in focus.
      - A scrubber is just a representation of the length of the data.
      - This approach can be combined with any of the raw performance approaches above, although the size of the primary display window might depend on the raw performance approach being used.
      - Minimap implementation may involve some combination of progressive datashading, lazy rendering, strided sampling, or combined use of xarray datatree (see below). The approach for a minimap also depends on the on-disk format because if using something partitioned like zarr and try to do strided sampling, it might just read the whole dataset (e.g. one sample per partition) and lock up the UI in the process.
    - xarray datatree:
      - promising way to have an on-disk file format already at different resolutions - you prepare the data to support multi-scale rendering of the data later.
      - This would also combine nicely with any of the raw performance approaches; e.g. you could store datashader-aggregared versions or LTTB decimated versions.
      - It could also be combined with the scrubber/minimap approach.
    - Improvements on how arrays are passed between Python and Bokeh
      - This is a Mateusz task, but Ian should be aware and involved.
- Hardware and user scenarios
  - DR: There is precedence for recommending researchers utilize a GPU/CUDA approach for other very popular neuro packages (e.g. [deeplabcut](https://deeplabcut.github.io/DeepLabCut/docs/installation.html#we-recommend-having-a-gpu)) and researchers are generally fine with that.
  - Probably the hardware tier to initially aim for is something like top-of-the-line macbook pro specs.
  - Unless it’s clearly the only useable option, we shouldn’t assume every user has access to a HPC cluster. 
    - Although a common scenario is that a lab has an enormous amount of data and it lives on some lab server and the researchers invest in server memory, cores, and decent GPU.
  - We could have to have HoloViz gridded data set guides that direct users toward certain approaches based on their type of data (videos, long but few timeseries, short but many timeseries, etc) and infrastructure, so it’s fine to have multiple solutions for large data handling.
- Data 
  - Imaging
    - specs:
      - Typically they record at 30fps
      - Most frame sizes are 608 x 608 pixels - some are 1k x 1k px
      - Videos are stored 1000 frames per .avi file.
      - A 10 minute video is around 4GB
      - Typically use FFV1 data compression (lossless)
      - Atypical longest recordings can last 48 hours (~1 TB) 
    - Datasets
      - [small demo videos](https://github.com/denisecailab/minian/tree/master/demo_movies) and [how to load them as array (follow steps up to 3.1)](https://minian.readthedocs.io/en/stable/pipeline/notebook_2.html)
      - They have offered to mail us larger datasets
  - Additional imaging data and specs, including for EEG, intracranial electrophysiology (ephys) forthcoming from Demetris