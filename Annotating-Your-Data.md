The Bento interface allows you to create, edit, and load multi-channel annotations. To see a list of external annotation formats that can be loaded into Bento, see [Supported Data Formats](https://github.com/annkennedy/bento/wiki/Supported-Data-Formats).

## Organization of Annotations
Bento annotations are divided into `Channels`, with multiple `Behaviors` annotated per channel. Bento allows any number of channels to be created, and allows multiple annotations per frame within a channel.

While nothing is stopping you from annotating everything in one channel, creating multiple channels can be useful for separating different _types_ of annotation, eg stimulus conditions vs. behavior, or for separating annotations for different animals in a video.

## Setting up Annotation Channels and Behaviors for a New Experiment
Bento's Annotation toolbar lets you create and manage new annotation channels and behavior labels.

![the Bento annotation toolbar](https://github.com/annkennedy/bento/blob/master/docs/bento_annotation_tools.png?raw=true)
_The "MARS" button will not appear unless you have integrated MARS with Bento (feature still in development)._

To create a new set of annotations for a video, you first need to add a `Channel` for those annotations, using the channel `Add` button. This will launch a channel creation dialog box; name the channel anything you like.

Creating a channel will toggle visibility of an annotation legend to the left of your movie; this will be populated with the list of behaviors you have defined for that channel.

Next, add one or more `Behaviors` with the behavior `Add` button. You will be prompted for a behavior name, followed by (if you haven't annotated for this behavior before) a one-character `hotkey` that you will use to toggle the start/stop of annotation. The hotkey can also be changed later.

![The annotation legend has been added to the left](https://github.com/annkennedy/bento/blob/master/docs/bento_creating_annotations.png?raw=true)

Click `Edit hotkeys` in this legend to change the hotkeys assigned to each behavior, or `Edit colors` to change the color associated with each behavior. If you've created an annotation with this name before, Bento will recover your preferred hotkey/color settings from past sessions.

You can also toggle the visibility of different behaviors on/off by clicking on their name in the legend.

## Adding, Removing, and Editing Annotations
Behavior annotations are toggled on/off by pressing that behavior's `hotkey`, which is listed next to the behavior's name in the `Annotation Legend`. For example, here annotation of the Approach behavior is toggled on/off by pressing <kbd>p</kbd>:
![Annotations in action]
(https://github.com/annkennedy/bento/blob/master/docs/annotation_demo.gif?raw=true)
When an annotation `hotkey` is toggled, scrolling/dragging creates a box highlighting the frames to be labeled on most panels with a time axis (including Traces, Spectrogram, Features, and fineAnnot). Pressing the `hotkey` again stops annotation and adds the annotated bout to the current channel.