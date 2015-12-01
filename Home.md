## Welcome to the SourceSeparation wiki!

## More to come!


### How to use this package
A simple example:

    import AudioSignal
    import Duet

    def main():
        path_to_file = '/path/to/file.wav'
        signal = AudioSignal.AudioSignal(path_to_file)

        duet = Duet.Duet(signal, nSources=2)
        duet.Run() 
        
        i = 0
        out_stem = '/new/path/output_{}.wav'
        for sig in duet.MakeAudioSignals():
            sig.WriteAudioFile(out_stem.format(str(i)))
            i += 1
