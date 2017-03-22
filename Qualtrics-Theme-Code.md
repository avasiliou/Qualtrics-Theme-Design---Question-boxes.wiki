Welcome to the Qualtrics-Theme-Design---Question-boxes wiki!

/*Change next and previous button colors ("static" and on mouseover/focus*/
.Skin #Buttons #NextButton, .Skin #Buttons #PreviousButton{background:#004A6A;border-color:#004A6A;color:#fff}
.Skin #Buttons #NextButton:hover, .Skin #Buttons #PreviousButton:hover{background:#004A6A;border-color:#004A6A;color:#fff}

 /* Change progress bar colour */
.Skin .ProgressBarFill{background-color:#004A6A;}
.Skin .ProgressBarFillContainerl{background-color:#004A6A;}
.Skin .ProgressBarContainer{border-collapse:collapse;border-right:4px solid #e8e8eb;border-left:2px solid #004A6A}

/*Change colors for most survey items including multiple choice and matrix table (radio buttons and checkboxes); surround colors for clicked-on dropdowns; sliders (bar and slider types, but not the star type); text entry box border color (when cursor is inside the box); and number labels for drag-and-drop ranking items*/
.Skin label.q-checkbox,.Skin label.q-radio{border:2px solid #004A6A;}
.Skin label.q-checkbox.q-focused,.Skin label.q-radio.q-focused{outline:#000 dotted thin}
.Skin label.q-radio.q-checked{background-color:#004A6A;}
.Skin label.q-radio.q-checked.q-focused{background-color:#004A6A}
.Skin label.q-checkbox.q-checked{background-color:#004A6A;}
.Skin label.q-checkbox.q-checked.q-focused{background-color:#004A6A}
.Skin label.q-checkbox.q-checked,.Skin label.q-radio.q-checked{background-color:#004A6A;border-color:#004A6A}

.Skin .TE textarea:focus,.Skin input.TextEntryBox:focus,.Skin input[type=text]:focus,.Skin input[type=password]:focus,.Skin input[type=search]:focus,.Skin select:focus,.Skin textarea:focus{border-color:#004A6A;}
.Skin .PGR .DragAndDrop .rank,.Skin .RO .DND .rank{background-color:#004A6A;color:#fff}
.Skin .RO .DND .rank,.Skin .RO .DND ul.Edited .rank,.Skin .RO .DND ul.NotEdited li:hover .rank{background:#004A6A;color:#fff}
.Skin .HBAR .trackHolderRel .track:hover,.Skin .HBAR .trackHolderRel.activated .track{border-color:#004A6A}
.Skin .SB input,.Skin .SS .horizontalbar .handle,.Skin .SS .verticalbar .SSTrack .handle,.Skin .horizontalbar .BarContainer:hover .bar,.Skin .horizontalbar .Slider .handle,.Skin .horizontalbar .activated .bar{background:#004A6A}
.Skin .SS .horizontalbar .handle:hover,.Skin .horizontalbar .Slider .handle:hover{background-color:#004A6A}

.Skin label.MultipleAnswer.q-checked{background-color:#004A6A;}
.Skin label.MultipleAnswer.q-checked.q-focused{background-color:#004A6A;}
.Skin label.SingleAnswer.q-checked{background-color:#004A6A;}
.Skin label.SingleAnswer.q-checked.q-focused{background-color:#004A6A;}

.Skin label.MultipleAnswer:hover,.Skin label.SingleAnswer:hover{background:#004A6A;border-color:#004A6A;color:#fff}
.Skin label.MultipleAnswer.q-focused,.Skin label.SingleAnswer.q-focused{background:#004A6A;border-color:#004A6A;color:#fff}
.Skin label.MultipleAnswer.q-checked,.Skin label.SingleAnswer.q-checked{background:#004A6A;border-color:#004A6A;color:#fff}
.Skin label.MultipleAnswer.q-checked.q-focused,.Skin label.SingleAnswer.q-checked.q-focused{background:#004A6A}
