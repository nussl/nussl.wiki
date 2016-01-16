## Welcome to the SourceSeparation wiki!

## More to come!


### How to use this package
A simple example:

    import nussl

    def main():
        path_to_file = '/path/to/file.wav'
        signal = nussl.AudioSignal(path_to_file)

        duet = nussl.Duet(signal, nSources=2)
        duet.Run() 
        
        i = 1
        output_name_stem = '/new/path/output_{}.wav'
        for sig in duet.MakeAudioSignals():
            sig.WriteAudioFile(output_name_stem.format(str(i)))
            i += 1
